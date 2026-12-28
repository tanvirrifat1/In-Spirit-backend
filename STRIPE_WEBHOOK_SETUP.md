# Stripe Webhook Setup (Production)

Production API: `https://api.inspiritmemora.app`

Stripe webhook secret (`whsec_...`) তৈরি করতে হয় Stripe Dashboard-এ endpoint বানিয়ে। Endpoint বানালেই Stripe secret দেখায়। এই secret দুটি `.env` এ বসাতে হবে।

## 1. Webhook URL

| | |
|---|---|
| **URL** | `https://api.inspiritmemora.app/api/webhooks/stripe/` |
| Method | `POST` (Stripe নিজে পাঠায়) |
| Auth | লাগে না। Signature দিয়ে verify হয় |
| View | `subscriptions/views.py` → `StripeWebhookView` |

**একটাই URL আছে।** দুটো endpoint-ই একই URL-এ যাবে, শুধু secret আলাদা (নিচে দেখুন)। শেষের `/` (trailing slash) বাদ দেবেন না।

---

## 2. Endpoint #1: Main (Subscriptions + Tribute payments)

Stripe Dashboard → **Developers → Webhooks → Add endpoint**

- **Endpoint URL:** `https://api.inspiritmemora.app/api/webhooks/stripe/`
- **Listen to:** `Events on your account`
- **Events to send:**

| Event | কেন লাগে |
|---|---|
| `checkout.session.completed` | Subscription কেনা, আর flower/donation payment সম্পন্ন হওয়া |
| `checkout.session.async_payment_succeeded` | Delayed payment method-এর tribute payment সফল হলে |
| `customer.subscription.created` | নতুন subscription তৈরি |
| `customer.subscription.updated` | Plan বদল, renewal, cancel-at-period-end, status বদল |
| `customer.subscription.deleted` | Subscription শেষ বা cancel (access বন্ধ হয়) |
| `invoice.payment_succeeded` | Renewal payment সফল |
| `invoice.payment_failed` | Renewal payment ব্যর্থ (`past_due`, grace period) |

কোড এই তিনটি event-ও handle করে (শুধু log/record, না দিলেও কাজ আটকাবে না):
`invoice.created`, `invoice.finalized`, `payment_intent.created`। চাইলে বাদ রাখুন, কম noise হবে।

**Add endpoint করার পর:** endpoint-এর পাতায় **Signing secret → Reveal** → `whsec_...` কপি করুন → এটাই `STRIPE_WEBHOOK_SECRET`।

---

## 3. Endpoint #2: Connect (Connected accounts)

Memorial owner-রা tribute টাকা তোলার জন্য Stripe Connect account খোলে। তাদের account-এর আপডেট আলাদা endpoint দিয়ে আসে।

Stripe Dashboard → **Developers → Webhooks → Add endpoint**

- **Endpoint URL:** `https://api.inspiritmemora.app/api/webhooks/stripe/` (একই URL)
- **Listen to:** `Events on Connected accounts`
- **Events to send:**

| Event | কেন লাগে |
|---|---|
| `account.updated` | Owner-এর onboarding/verification/payout status সিঙ্ক |

Signing secret কপি করুন → এটাই `STRIPE_CONNECT_WEBHOOK_SECRET`।

> Connect ব্যবহার না করলে (tribute withdraw বন্ধ) এই endpoint বানানো লাগবে না। তখন `STRIPE_CONNECT_WEBHOOK_SECRET` খালি রাখুন।

---

## 4. `.env` এ বসানো

Production সার্ভারের `.env` (এই repo-র লোকাল `.env` নয়):

```env
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxxxxxxxxx           # Endpoint #1 এর secret
STRIPE_CONNECT_WEBHOOK_SECRET=whsec_yyyyyyyyyyyyyyyyyyyyyyyy   # Endpoint #2 এর secret
```

তারপর container restart করুন:

```bash
docker compose up -d --force-recreate server
```

**গুরুত্বপূর্ণ:**
- `STRIPE_WEBHOOK_SECRET` খালি থাকলে webhook endpoint সবসময় `400` ফেরত দেয়, Connect secret থাকলেও। তাই এটা অবশ্যই বসাতে হবে।
- Test mode আর Live mode-এর secret আলাদা। Dashboard-এর উপরের **Test mode** টগল দেখে নিন। Production-এ `sk_live_...` key-এর সাথে **Live mode**-এ বানানো endpoint-এর secret মিলতে হবে। না মিললে সব event `400` (invalid signature) পাবে।
- Secret গিট/চ্যাটে শেয়ার করবেন না। আগে একবার hardcoded secret ছিল (`CHANGES_2026-11-15.md`), তা rotate করা হয়েছে।

---

## 5. যাচাই করা

1. Dashboard → Webhooks → endpoint → **Send test webhook** → `customer.subscription.updated` পাঠান। Response `200` আসা উচিত।
2. Endpoint-এর **Event deliveries** ট্যাবে সব event-এর পাশে `200` দেখুন।
3. Django admin → **Subscriptions → Webhook events**: event এসেছে এবং `processed = True` কিনা দেখুন।
4. সার্ভারে লগ: `docker compose logs server | grep -i webhook` অথবা `stripe_webhooks.log`।

### সাধারণ সমস্যা

| লক্ষণ | কারণ |
|---|---|
| সব delivery `400` | `STRIPE_WEBHOOK_SECRET` খালি, ভুল, অথবা Test/Live mode মেলেনি |
| `404` | URL-এ `/api/` বা শেষের `/` বাদ গেছে |
| `403 subscription_required` | হওয়ার কথা নয় (webhook `ALWAYS_ALLOWED`)। হলে middleware config দেখুন |
| `302`/redirect | Nginx http→https redirect। Endpoint URL-এ `https://` দিন |
| Event আসে কিন্তু `processed = False` | handler-এ error, লগ দেখুন। Stripe নিজে retry করবে |

---

## 6. লোকাল টেস্ট (ঐচ্ছিক)

```bash
stripe listen --forward-to localhost:8000/api/webhooks/stripe/
# যে whsec_... প্রিন্ট করবে সেটা লোকাল .env এর STRIPE_WEBHOOK_SECRET এ বসান
```

লোকালে Stripe পৌঁছাতে না পারলেও অ্যাপ checkout শেষে *confirm* endpoint কল করে, তাই ওটা webhook ছাড়াই চলে। Production-এ webhook-ই renewal/cancel/payment-failed সিঙ্কের একমাত্র উপায়।
