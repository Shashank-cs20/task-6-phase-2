1. Secrets management

aws secretsmanager create-secret \
  --name placemux/prod/payments \
  --secret-string '{
    "STRIPE_SECRET_KEY":      "sk_live_xxx",
    "STRIPE_WEBHOOK_SECRET":  "whsec_xxx",
    "PAYMENT_ENCRYPTION_KEY": "xxx"
  }'
 infra/modules/secrets/main.tf
resource "aws_secretsmanager_secret" "payments" {
  name                    = "${var.app_name}/${var.environment}/payments"
  recovery_window_in_days = 7

  tags = {
    Environment = var.environment
  }
}

resource "aws_secretsmanager_secret_rotation" "payments" {
  secret_id           = aws_secretsmanager_secret.payments.id
  rotation_lambda_arn = aws_lambda_function.rotate_secret.arn
  rotation_rules {
    automatically_after_days = 30
  }
}

resource "aws_iam_policy" "read_payment_secrets" {
  name = "${var.app_name}-${var.environment}-payment-secrets"
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["secretsmanager:GetSecretValue"]
      Resource = aws_secretsmanager_secret.payments.arn

2. Webhook endpoint
   // src/webhooks.js
const stripe  = require('stripe');
const { getSecret } = require('./secrets');
const { Pool }      = require('pg');
const db = new Pool({ connectionString: process.env.DATABASE_URL });

const handleWebhook = async (req, res) => {
  const { STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET } = await getSecret(
    'placemux/prod/payments'
  );

  const sig    = req.headers['stripe-signature'];
  const client = stripe(STRIPE_SECRET_KEY);

  let event;
  try {
    event = client.webhooks.constructEvent(req.body, sig, STRIPE_WEBHOOK_SECRET);
  } catch (err) {
    return res.status(400).json({ error: Webhook signature invalid: ${err.message} });
  }

  await db.query(
    'INSERT INTO webhook_events (id, type, payload, received_at) VALUES ($1,$2,$3,NOW())',
    [event.id, event.type, JSON.stringify(event.data)]
  );

  switch (event.type) {
    case 'payment_intent.succeeded':
      await handlePaymentSuccess(event.data.object);
      break;
    case 'payment_intent.payment_failed':
      await handlePaymentFailed(event.data.object);
      break;
    case 'customer.subscription.deleted':
      await handleSubscriptionCancelled(event.data.object);
      break;
  }

  res.json({ received: true });
};

const handlePaymentSuccess = async (intent) => {
  await db.query(
    'UPDATE orders SET status=$1, paid_at=NOW() WHERE payment_intent_id=$2',
    ['paid', intent.id]
  );
};

const handlePaymentFailed = async (intent) => {
  await db.query(
    'UPDATE orders SET status=$1 WHERE payment_intent_id=$2',
    ['failed', intent.id]
  );
};

const handleSubscriptionCancelled = async (sub) => {
  await db.query(
    'UPDATE subscriptions SET status=$1, cancelled_at=NOW() WHERE stripe_id=$2',
    ['cancelled', sub.id]
  );
};

module.exports = { handleWebhook };
// src/app.js
app.post(
  '/webhooks/stripe',
  express.raw({ type: 'application/json' }),
  handleWebhook
);

3. Database
-- migrations/001_payments.sql
CREATE TABLE webhook_events (
  id          TEXT PRIMARY KEY,
  type        TEXT        NOT NULL,
  payload     JSONB       NOT NULL,
  received_at TIMESTAMPTZ NOT NULL,
  processed   BOOLEAN     DEFAULT false
);

CREATE TABLE orders (
  id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id            UUID        NOT NULL,
  amount             INTEGER     NOT NULL,
  currency           TEXT        NOT NULL DEFAULT 'inr',
  status             TEXT        NOT NULL DEFAULT 'pending',
  payment_intent_id  TEXT,
  paid_at            TIMESTAMPTZ,
  created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE subscriptions (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID NOT NULL,
  stripe_id    TEXT NOT NULL UNIQUE,
  status       TEXT NOT NULL DEFAULT 'active',
  cancelled_at TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_payment_intent  ON orders(payment_intent_id);
CREATE INDEX idx_orders_status          ON orders(status);
CREATE INDEX idx_webhook_events_type    ON webhook_events(type);

4. Idempotency + retry
// src/middleware/idempotency.js
const idempotency = async (req, res, next) => {
  const key = req.headers['idempotency-key'];
  if (!key) return next();

  const { rows } = await db.query(
    'SELECT response FROM idempotency_keys WHERE key=$1', [key]
  );

  if (rows.length) return res.json(rows[0].response);

  const orig = res.json.bind(res);
  res.json = async (data) => {
    await db.query(
      'INSERT INTO idempotency_keys (key, response, created_at) VALUES ($1,$2,NOW())',
      [key, JSON.stringify(data)]
    );
    orig(data);
  };

  next();
};

module.exports = { idempotency };

5. Kubernetes secrets + network policy
kubectl create secret generic payment-secrets \
  --from-literal=AWS_REGION=ap-south-1 \
  --from-literal=AWS_ROLE_ARN=arn:aws:iam::<account>:role/placemux-prod \
  -n production
   # k8s/production/netpol-payments.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-webhook
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: my-app
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - port: 3000

  Expected output:
  secrets       keys visible, values masked
webhook       200 received:true
db events     payment_intent.succeeded stored
order         status=paid, paid_at set
bad signature 400 Webhook signature invalid  }]
  })
}

<img width="1536" height="1024" alt="ss2601" src="https://github.com/user-attachments/assets/5514b21e-e057-43d9-9020-0f9c19eb6210" />
