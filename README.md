# Magic Body

Luxury non-invasive body contouring & skincare studio — public website, customer portal, and admin dashboard.

## Stack
- Next.js 14 (App Router) + TypeScript + Tailwind CSS
- Supabase (Postgres, Auth, Storage, Edge Functions, Row-Level Security)
- Paystack (Nigerian payments) via Supabase Edge Function
- Deployed on Vercel

---

## Supabase Project

This app is connected to the Supabase project:

- **Name:** `magic-body`
- **Project ref:** `pdnsrvlubfkbihndqhiq`
- **Organization:** Salt City Property
- **Region:** eu-west-2 (London)
- **Dashboard:** https://supabase.com/dashboard/project/pdnsrvlubfkbihndqhiq

The project URL and anon/publishable key are already baked into `lib/supabase/config.ts` (the anon key is safe to expose client-side — everything is protected by row-level security). You can override them with env vars instead if you prefer:

```
NEXT_PUBLIC_SUPABASE_URL=https://pdnsrvlubfkbihndqhiq.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=sb_publishable_...
```

---

## What's New in This Update

- **Hero image**: Admin → Website Settings now has an uploader for the homepage hero image (right-hand side of the hero section). Uploads go to the `site-images` bucket and update instantly.
- **Before/after gallery**: Gallery entries now take two separate uploads — a "before" photo and an "after" photo — grouped and displayed together as one result on the public Results Gallery page.
- **Admin can create users directly**: Admin → Customers → **+ Add User** lets an administrator create a brand-new account with an email, a password they set, and a role (Client / Staff / Admin) — no signup flow or email confirmation needed, the account is ready to sign in immediately. This is powered by a second Supabase Edge Function, `admin-create-user`, which uses the service role key server-side and independently re-checks that the caller is really an admin before creating anything.
- **Grant/revoke admin from existing customers**: Admin → Customers now has both "Make/Remove Staff" and "Make/Remove Admin" per row.
- **Fixed a real bug**: an earlier security lockdown accidentally broke every admin-only permission check across the whole app (see below). This is fixed and verified directly against the database.

### ⚠️ You must redeploy to Vercel for frontend changes to take effect
Everything described above that lives in **application code** (success pages, Paystack UI, hero image display, before/after gallery layout, the Create User form) only exists in this codebase — redeploy this project to Vercel to see it live. Anything that lives in **Supabase** (database schema, RLS policies, the two Edge Functions, the admin email allowlist) is already live in your project right now and needs no redeploy.

---

## Admin Access



- The only administrator entry point is **/admin** — it is not linked anywhere on the public site.
- `bennyreal10@gmail.com` and `contact@blackhabit.co.uk` are hardwired at the database level to receive the admin role the instant either email signs up.
- To get in: go to `/signup`, create an account with one of those emails, confirm it (see Email Confirmation below), then sign in at `/admin`.

---

## Email Confirmation Setup (required manual step)

The app includes a branded confirmation-success page at `/auth/success` (and `/auth/error` for expired/invalid links), served by a route handler at `/auth/confirm`. For Supabase to actually send people there, you need to update two things in the Supabase Dashboard (**Authentication → URL Configuration** and **Authentication → Email Templates**) — this can't be done via API/migration:

1. **URL Configuration**
   - **Site URL:** set to your deployed domain, e.g. `https://your-domain.com`
   - **Redirect URLs:** add `https://your-domain.com/auth/confirm` (and `http://localhost:3000/auth/confirm` for local dev)

2. **Email Templates → Confirm signup**
   Replace the default body's link:
   ```
   {{ .ConfirmationURL }}
   ```
   with:
   ```
   {{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=signup
   ```
   This routes the click through your own `/auth/confirm` handler (which calls `verifyOtp` and redirects to `/auth/success`) instead of Supabase's hosted verify page.

   Do the same for the **Magic Link** and **Reset Password** templates if/when you use those flows, swapping `type=signup` for `type=magiclink` or `type=recovery` respectively.

---

## Paystack Integration (Nigerian customers)

When a customer's selected currency is **NGN**, both the shop checkout and the booking-deposit step switch from "record now, pay later" to a real **Paystack Inline** payment popup. Flow:

1. Customer completes the checkout/booking form → order/booking is created with `status = 'pending'`.
2. The Paystack popup opens for the exact NGN amount.
3. On successful payment, the browser calls a Supabase **Edge Function** (`paystack-verify`, already deployed) with the transaction reference.
4. The Edge Function independently verifies the transaction with Paystack's API (using your secret key, never exposed to the browser), checks the amount matches, and — only then — flips the order to `paid` / booking to `confirmed` using the service role key (bypassing RLS safely, server-side).

### What you need to set

**1. Frontend (Vercel) environment variable — public key:**
```
NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY=pk_live_xxxxxxxx   (or pk_test_... while testing)
```

**2. Supabase Edge Function secret — secret key** (set via Supabase CLI or Dashboard → Edge Functions → paystack-verify → Secrets; this is NOT the same as the Vercel env var and must never be put in frontend code):
```
supabase secrets set PAYSTACK_SECRET_KEY=sk_live_xxxxxxxx --project-ref pdnsrvlubfkbihndqhiq
```
or via the dashboard: **Edge Functions → Manage secrets**.

Get both keys from your Paystack Dashboard → Settings → API Keys & Webhooks.

Until `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY` is set, the "Pay with Paystack" button will show a friendly inline message instead of failing silently.

### Other currencies / cards (Stripe, etc.)
Non-NGN checkout currently records the order/booking as `pending` without collecting payment (as agreed, to be wired up later). When you're ready to add Stripe for card payments in other currencies, the same pattern used for Paystack (create pending record → collect payment → verify server-side → flip to paid) is the one to follow.

---

## Admin User Creation

Admin → Customers → **+ Add User** calls a second Edge Function, `admin-create-user`. Unlike Paystack, this needs **no extra secrets from you** — it uses `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`, which Supabase injects into every Edge Function automatically. The function:
1. Verifies the caller's own session token is valid.
2. Independently checks (server-side, against the database) that the caller actually holds the `admin` role — a non-admin calling this function directly gets rejected with a 403, regardless of what the frontend shows.
3. Creates the new user with `email_confirm: true` (no confirmation email needed) and applies the chosen role.

---

## Environment Variables Summary

| Variable | Where | Required? |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Vercel | No (defaults baked in) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Vercel | No (defaults baked in) |
| `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY` | Vercel | Yes, to enable Paystack |
| `PAYSTACK_SECRET_KEY` | Supabase Edge Function secret (not Vercel) | Yes, to enable Paystack |

---

## Notes for going further
- **Currency:** Multi-currency display uses static indicative conversion rates in `lib/currency.ts`. Swap in a live FX API for production accuracy — Paystack charges use whatever rate is set there at the time of payment.
- **Imagery:** Product, gallery, and review images use a real Supabase Storage upload flow in the admin dashboard (buckets: `product-images`, `gallery-images`, `review-photos`).
- **Staff role:** Admins can promote a customer to `staff` from **Admin → Customers**. Staff currently have the same read access as admins on bookings/services but cannot manage roles or delete records — extend `is_staff_or_admin` policies in the database if you want staff to do more.
