# Stripe Webhook Setup Guide

**Project:** Inspirit (Jordyn) Backend
**Production API:** `https://api.inspiritmemora.app`
**Audience:** Account owner / administrator of the Stripe account

---

## 1. Overview

The Inspirit app uses Stripe for three things:

- **Subscriptions:** paid plans, renewals, cancellations and failed payments
- **Memorial tributes:** flowers and donations paid by visitors
- **Payouts to memorial owners:** through Stripe Connect accounts

Stripe reports what happens in each of these (a payment succeeded, a subscription was cancelled, an owner finished onboarding) by sending a message to our server. This message is called a **webhook**. Without it, the app cannot keep subscriptions, renewals and payouts up to date.

To accept these messages securely, our server needs two **signing secrets** (values that start with `whsec_`). Stripe generates them when you create the webhook endpoints described below. This guide explains how to create the endpoints and where to find the secrets.

**Time required:** about 10 minutes.
**Access required:** Admin or Developer role on the Stripe account.

---

## 2. Before you start

1. Log in to the [Stripe Dashboard](https://dashboard.stripe.com).
2. Check the **Test mode** toggle (top right of the Dashboard).
   - For the live app, **Test mode must be OFF** (you are working in *Live mode*).
   - Secrets from Test mode and Live mode are different and are **not interchangeable**. The mode must match the API keys the server uses. For production this is Live mode.
3. Stripe Connect must be enabled on the account (needed for Endpoint 2 below). It is under **Settings → Connect**.

---

## 3. Endpoint 1: Subscriptions and tribute payments

1. Go to **Developers → Webhooks** and click **Add endpoint**.
2. **Endpoint URL**, enter exactly:

   ```
   https://api.inspiritmemora.app/api/webhooks/stripe/
   ```

   The trailing `/` is required.
3. **Listen to:** select **Events on your account**.
4. Click **Select events** and add these 7 events:

   | Event | Purpose |
   |---|---|
   | `checkout.session.completed` | A subscription, flower or donation checkout was completed |
   | `checkout.session.async_payment_succeeded` | A delayed payment (for example a bank debit) finally succeeded |
   | `customer.subscription.created` | A new subscription started |
   | `customer.subscription.updated` | Plan change, renewal, or cancellation scheduled |
   | `customer.subscription.deleted` | A subscription ended, so the user's access is removed |
   | `invoice.payment_succeeded` | A renewal payment succeeded |
   | `invoice.payment_failed` | A renewal payment failed, so the user is put in a grace period |

5. Click **Add endpoint**.
6. On the endpoint page, find **Signing secret** and click **Reveal**. Copy the value (starts with `whsec_`).

   This is the **Main webhook secret**.

---

## 4. Endpoint 2: Connected accounts (payouts to memorial owners)

Skip this section only if payouts to memorial owners are not in use.

1. Go to **Developers → Webhooks** and click **Add endpoint** again.
2. **Endpoint URL**, enter the **same URL** as before:

   ```
   https://api.inspiritmemora.app/api/webhooks/stripe/
   ```
3. **Listen to:** select **Events on Connected accounts**.
4. Click **Select events** and add 1 event:

   | Event | Purpose |
   |---|---|
   | `account.updated` | An owner's Stripe onboarding, verification or payout status changed |

5. Click **Add endpoint**, then **Reveal** the **Signing secret** and copy it.

   This is the **Connect webhook secret**.

---

## 5. Sending the secrets to us

Please send us the two values:

| Name | Value |
|---|---|
| Main webhook secret (Endpoint 1) | `whsec_...` |
| Connect webhook secret (Endpoint 2) | `whsec_...` |

> **Security:** these secrets let anyone forge payment notifications to the app. Please do **not** send them by plain email or chat. Use a password manager share, a one-time secret link, or a call. We will store them only in the server's private configuration, never in the code repository.

We will add them to the server and restart it. You do not need to do anything else on the server.

---

## 6. Verifying that it works

After we confirm the secrets are installed:

1. In Stripe, open the **Main** endpoint and click **Send test webhook**. Choose `customer.subscription.updated` and send it.
2. The result should show **200 OK**.
3. Open the **Event deliveries** tab. Delivered events should show a green **200** status.

If anything shows a different status, see the table below or send us a screenshot of the delivery details.

---

## 7. Troubleshooting

| What you see in Stripe | Likely cause | Fix |
|---|---|---|
| **400** on every delivery | Secret missing or wrong on our server, or Test/Live mode mismatch | Tell us; we will re-check the secret and the mode |
| **404** | URL typed incorrectly | The URL must match exactly, including `/api/` and the trailing `/` |
| **Timeout / 5xx** | Server temporarily unavailable | Stripe retries automatically for up to 3 days. Tell us if it persists |
| No events at all | Endpoint created in the wrong mode (Test vs Live) | Recreate it in Live mode |

---

## 8. Notes

- Stripe automatically retries failed deliveries, and our server processes each event only once, so retries are safe.
- If you ever **roll** (regenerate) a signing secret in the Dashboard, send us the new value right away, because the old one stops working after Stripe's grace period.
- If you add more events later, tell us first. Events the app does not know about are ignored, so they will not cause errors but they will not do anything either.

---

## Quick reference

| Item | Value |
|---|---|
| Webhook URL (both endpoints) | `https://api.inspiritmemora.app/api/webhooks/stripe/` |
| Endpoint 1 mode | Events on **your account** |
| Endpoint 1 events | `checkout.session.completed`, `checkout.session.async_payment_succeeded`, `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_succeeded`, `invoice.payment_failed` |
| Endpoint 2 mode | Events on **Connected accounts** |
| Endpoint 2 events | `account.updated` |
| Secrets needed from you | 2 (`whsec_...` for each endpoint) |
