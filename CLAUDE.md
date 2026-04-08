# CLAUDE.md — Budget App Project Briefing

> Claude Code should read this file at the start of every session. This is the single source of truth for the project architecture, decisions made, and build order.

---

## Project Overview

We are building a **personal budget tracking web app** (Progressive Web App) that:

- Connects to real UK bank accounts via **Open Banking (TrueLayer)**
- Automatically syncs and categorises transactions
- Allows users to set budget "buckets" and tracks spend against them
- Includes a **house deposit savings goal tracker**
- Is secured behind **mandatory MFA (TOTP)**
- Is deployable to **Vercel** (free tier) with a **Supabase** backend (free tier)

This is a personal/test project for one user (Callum). No payments, no card storage, no money movement — **read-only bank access only**.

---

## Tech Stack (Confirmed)

| Layer | Technology | Notes |
|---|---|---|
| Frontend | React PWA | Mobile-first, installable on phone |
| Backend / DB | Supabase | Auth, database, real-time |
| Bank Sync | TrueLayer API | Open Banking middleware — sandbox for dev |
| Hosting | Vercel | Free tier, auto-deploys from GitHub |
| Auth | Supabase Auth + TOTP MFA | MFA is mandatory — no bypass |

---

## Architecture

```
User's Phone (PWA installed)
        ↓
React Frontend (Vercel)
        ↓
Supabase (Auth + PostgreSQL DB)
        ↓
TrueLayer API (Open Banking)
        ↓
User's Bank (Lloyds, Starling, etc.) — READ ONLY
```

---

## Security Requirements (Non-Negotiable)

> This section is law. No exceptions. Every item below must be implemented before any feature is considered complete.

### Authentication & Sessions
- **MFA is mandatory** — TOTP via Google Authenticator style app. Enforced on signup. No bypass route in code, ever.
- **MFA enforced at DB level too** — use auth.jwt() in RLS policies to require Assurance Level 2 (MFA verified) for sensitive operations, not just at the app layer
- **Short-lived JWTs** — access tokens expire quickly; use Supabase refresh token rotation
- **Session timeout** — auto-logout after 15 minutes of inactivity
- **New device/location alert** — email the user when a login occurs from an unrecognised device or location
- **Secure password reset** — time-limited single-use tokens only; never reusable links

### Data Storage
- **No card numbers stored** — only bank name + last 4 digits for display (e.g. "Lloyds 4821")
- **No bank credentials stored** — TrueLayer handles bank login via OAuth redirect; we never see or touch the user's bank password
- **TrueLayer tokens encrypted at rest** — access/refresh tokens from TrueLayer are sensitive; store encrypted in DB, never plaintext
- **No sensitive data in localStorage** — use Supabase httpOnly session management only; nothing financial in browser storage
- **AES-256 encryption at rest** — Supabase handles this by default; do not disable

### API & Backend
- **Service role key is server-side ONLY** — never reference SUPABASE_SERVICE_ROLE_KEY anywhere in the React frontend. It bypasses all RLS and is a full DB compromise if exposed
- **Anon key is safe with RLS** — the public anon key can be in the frontend because RLS enforces row-level access per user
- **HTTPS enforced everywhere** — no HTTP fallback; Vercel enforces this by default
- **Rate limiting on all write endpoints** — prevent brute force and abuse on auth and data mutation routes
- **No stack traces to client** — catch all errors server-side; return generic messages to the user; log detail server-side only
- **Input validation on both sides** — validate and sanitise on frontend AND backend; never trust client input alone
- **Read-only bank access** — Open Banking is read-only by law; no payment functionality ever

### Row Level Security (RLS) — Critical

RLS is the single most important security control in this app. Every table in the public schema must have it enabled with no exceptions.

- **RLS on every single table** — any table without RLS is exposed to anyone with the anon key
- **Separate policies per operation** — never use FOR ALL; write explicit SELECT, INSERT, UPDATE, DELETE policies separately
- **Always scope to authenticated role** — use TO authenticated on every policy to block anon users before the policy logic even runs
- **Index user_id columns** — RLS policies filtering by user_id = auth.uid() need an index or they scan every row; 100x+ performance impact on large tables

Example RLS pattern to apply to every table:

```sql
-- SELECT: users see only their own rows
CREATE POLICY "select_own_data" ON transactions
FOR SELECT TO authenticated
USING ((select auth.uid()) = user_id);

-- INSERT: users can only insert their own rows
CREATE POLICY "insert_own_data" ON transactions
FOR INSERT TO authenticated
WITH CHECK ((select auth.uid()) = user_id);

-- UPDATE: users can only update their own rows
CREATE POLICY "update_own_data" ON transactions
FOR UPDATE TO authenticated
USING ((select auth.uid()) = user_id);

-- DELETE: users can only delete their own rows
CREATE POLICY "delete_own_data" ON transactions
FOR DELETE TO authenticated
USING ((select auth.uid()) = user_id);

-- Index to prevent full table scans on every RLS check
CREATE INDEX idx_transactions_user_id ON transactions(user_id);
```

MFA enforcement at DB policy level for sensitive operations:

```sql
-- Require MFA verification (Assurance Level 2) to disconnect a bank account
CREATE POLICY "mfa_required_for_account_deletion" ON accounts
FOR DELETE TO authenticated
USING (
  (select auth.uid()) = user_id
  AND (auth.jwt()->>'aal') = 'aal2'
);
```

### OWASP Top 10 2025 — Applied to This App

| Risk | Our Mitigation |
|---|---|
| A01 Broken Access Control | RLS on every table, MFA enforced at DB policy level |
| A02 Security Misconfiguration | Service role key never in frontend, env vars only |
| A03 Cryptographic Failures | AES-256 at rest, TLS 1.3 in transit, TrueLayer tokens encrypted |
| A05 Injection | Supabase uses parameterised queries; validate and sanitise all input |
| A07 Authentication Failures | Mandatory MFA, session timeout, secure reset flow |
| A09 Logging and Alerting Failures | Server-side logging only; new device alerts emailed to user |
| A10 Mishandling Exceptional Conditions (new 2025) | Never fail open; all errors caught explicitly; no stack traces to client |

### User-Facing Security Features (Must Build)
- HaveIBeenPwned API check on signup — warn if email appears in a known data breach
- Password minimum 12 characters with complexity enforced
- Login notification email on new device or location
- Visible "Connected Accounts" page so user always knows what banks are linked
- One-click "disconnect bank" that immediately revokes the TrueLayer token
- "Sign out all devices" option in settings

---

## Data Model

### What we store (Supabase PostgreSQL)

```sql
-- Users (managed by Supabase Auth)
users
  id uuid PRIMARY KEY
  email text
  mfa_enabled boolean DEFAULT true

-- Connected bank accounts (via TrueLayer)
accounts
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  bank_name text                          -- e.g. "Lloyds"
  last_four text                          -- e.g. "4821" — last 4 digits ONLY
  truelayer_account_id text
  truelayer_access_token_encrypted text   -- encrypted at rest, never plaintext
  truelayer_refresh_token_encrypted text  -- encrypted at rest, never plaintext
  created_at timestamptz

-- Transactions (synced from TrueLayer)
transactions
  id uuid PRIMARY KEY
  account_id uuid REFERENCES accounts
  user_id uuid REFERENCES users
  amount decimal
  description text          -- raw merchant name from bank
  date date
  auto_category text        -- Layer 1: system default category
  user_category text        -- Layer 2: user override
  merchant_name text        -- normalised merchant (e.g. "McDonald's")
  created_at timestamptz

-- Merchant rules (user-defined overrides)
merchant_rules
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  merchant_name text        -- e.g. "McDonald's"
  category text             -- e.g. "Treats"
  created_at timestamptz

-- Budget buckets
budgets
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  name text                 -- e.g. "Treats", "Food & Drink", "Essential"
  monthly_limit decimal
  colour text               -- hex for UI
  is_essential boolean
  created_at timestamptz

-- Savings goals
savings_goals
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  name text                 -- e.g. "House Deposit"
  target_amount decimal     -- e.g. 30000.00
  current_amount decimal
  monthly_contribution decimal
  target_date date
  created_at timestamptz

-- Delegates (future feature — design DB now, build UI later)
delegates
  id uuid PRIMARY KEY
  owner_user_id uuid REFERENCES users
  delegate_user_id uuid REFERENCES users
  permission_level text     -- 'view_only' for now
  created_at timestamptz

-- Security audit log (wire up from day one)
security_events
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  event_type text           -- "login", "new_device", "bank_connected", "bank_disconnected", "mfa_enrolled", "password_changed"
  ip_address text
  user_agent text
  created_at timestamptz
```

---

## Two-Layer Categorisation System

This is the core smart feature. Every transaction goes through two layers:

```
Transaction arrives from TrueLayer
        ↓
LAYER 1 — AUTO CATEGORY (system default)
Merchant name matched against keyword rules
e.g. "McDonald's" → "Food & Drink"
        ↓
LAYER 2 — MERCHANT RULE (user override, stored in merchant_rules table)
If user has set a rule for this merchant, it overrides Layer 1
e.g. User set "McDonald's" → "Treats"
Rule persists forever — set once, applies to all future transactions
        ↓
Final category applied to transaction
User can still manually override individual transactions on top of this
```

---

## Feature List (Build Order)

### Phase 1 — Foundation
- [ ] Supabase project setup (schema above, RLS on every table from day one)
- [ ] React PWA scaffolding with Vite + TypeScript
- [ ] Supabase Auth integration
- [ ] MFA (TOTP) — mandatory on signup, enforced on login, enforced at DB policy level
- [ ] Basic routing (dashboard, login, settings)
- [ ] Security event logging wired up

### Phase 2 — Core App
- [ ] Dashboard UI (mobile-first, 390px base width)
- [ ] Budget bucket creation and management
- [ ] Savings goal tracker with timeline projection
- [ ] Manual transaction entry (fallback before bank sync)
- [ ] HaveIBeenPwned check on signup
- [ ] New device login email alert

### Phase 3 — Bank Sync
- [ ] TrueLayer sandbox integration
- [ ] Account connection flow (OAuth redirect to bank)
- [ ] Transaction sync and encrypted token storage
- [ ] Layer 1 auto-categorisation engine
- [ ] Layer 2 merchant rules engine
- [ ] Transaction list UI with override capability
- [ ] One-click bank disconnect with immediate token revocation

### Phase 4 — Polish & Deploy
- [ ] PWA manifest + service worker (installable on phone)
- [ ] Mobile UI polish
- [ ] Rate limiting on write endpoints
- [ ] Vercel deployment + GitHub auto-deploy

### Phase 5 — Future (design DB for it now, build later)
- [ ] Delegate/shared access system
- [ ] TrueLayer live (real banks, not sandbox)
- [ ] Export to CSV / Google Sheets sync
- [ ] Capacitor wrapper for App Store distribution

---

## Default Budget Buckets (Seed Data)

| Bucket | Essential? | Colour |
|---|---|---|
| Rent & Housing | Yes | #3B82F6 |
| Bills & Utilities | Yes | #6366F1 |
| Transport | Yes | #8B5CF6 |
| Food & Drink | Yes | #10B981 |
| Groceries | Yes | #059669 |
| Subscriptions | No | #F59E0B |
| Treats & Eating Out | No | #EF4444 |
| Shopping | No | #EC4899 |
| Savings | Yes | #14B8A6 |

---

## Layer 1 Auto-Category Rules (Seed Data)

| Keyword match | Auto category |
|---|---|
| McDonald's, KFC, Burger King, Subway, Greggs | Food & Drink |
| Tesco, Sainsbury's, Asda, Lidl, Aldi, Morrisons | Groceries |
| Netflix, Spotify, Amazon Prime, Disney+ | Subscriptions |
| TfL, National Rail, Trainline, fuel stations | Transport |
| Amazon (non-Prime), ASOS, Next, Primark | Shopping |
| Lloyds, Barclays, Nationwide (bank transfers) | Transfers — exclude from budgets |

---

## Key Decisions Already Made

1. **PWA not native app** — no App Store, installs on phone via browser
2. **Vite + React + TypeScript** — not Create React App; faster and modern
3. **TrueLayer for Open Banking** — free sandbox for dev, 95%+ UK bank coverage for live
4. **Supabase for everything backend** — auth, DB, real-time, all free tier
5. **Vercel for hosting** — free, auto-deploys from GitHub on every push
6. **MFA non-negotiable** — enforced at app layer AND database policy level
7. **Last 4 digits only** — never store full account or card numbers
8. **Read-only bank access** — no payment functionality ever
9. **TrueLayer tokens encrypted** — stored AES-256 encrypted in DB, never plaintext
10. **Delegates in DB from day one** — schema designed for it, UI built in Phase 5
11. **Savings goal in Phase 2** — core feature, not an afterthought
12. **Security event log from day one** — full audit trail

---

## Environment Variables

```env
# Supabase
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key          # safe in frontend with RLS enabled
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key         # SERVER SIDE ONLY — NEVER in frontend

# TrueLayer
VITE_TRUELAYER_CLIENT_ID=your_truelayer_client_id
TRUELAYER_CLIENT_SECRET=your_truelayer_secret           # SERVER SIDE ONLY — NEVER in frontend
VITE_TRUELAYER_REDIRECT_URI=http://localhost:5173/callback   # update for prod

# Token encryption
TOKEN_ENCRYPTION_KEY=your_32_byte_key                   # SERVER SIDE ONLY — for TrueLayer token storage
```

---

## Rules for Claude Code

- Always use **TypeScript** — no `any` types permitted
- **Vite** not Create React App
- Mobile-first — base width 390px, scale up
- **RLS must exist on a table before writing any query against it** — do not write application code querying a table that doesn't have RLS enabled
- Never log tokens, account IDs, amounts, or any financial data to console in any environment
- **Service role key must never appear in any file under /src** — if you find yourself doing this, stop and restructure using a server-side function or Supabase Edge Function
- All errors must be caught explicitly — no unhandled promise rejections, no raw errors surfacing to UI
- Write a security_events log entry for: login, logout, new device, bank connected, bank disconnected, MFA enrolled, password changed
- TrueLayer sandbox for all dev work — document clearly where to swap credentials for live
- Keep components small — one responsibility per component

---

## Useful Links

- Supabase docs: https://supabase.com/docs
- Supabase Auth MFA: https://supabase.com/docs/guides/auth/auth-mfa
- Supabase RLS: https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase API security: https://supabase.com/docs/guides/api/securing-your-api
- TrueLayer sandbox: https://docs.truelayer.com
- TrueLayer UK bank coverage: https://docs.truelayer.com/docs/bank-coverage
- Vercel docs: https://vercel.com/docs
- HaveIBeenPwned API: https://haveibeenpwned.com/API/v3
- OWASP Top 10 2025: https://owasp.org/Top10/2025/0x00_2025-Introduction/

---

## Scalability & Limitations

> This section documents known limitations of the current stack and the upgrade path if this ever becomes a real product. Build with these in mind from day one.

### Supabase Free Tier Limits

| Limit | Free Tier | Notes |
|---|---|---|
| Database size | 500MB | Approx 500k transactions before upgrade needed |
| Monthly active users | 50,000 | Not relevant for personal use |
| Inactivity pause | 7 days | Project pauses if unused — 30s wake time. Annoying for personal use. |
| Edge Function invocations | 500k/month | Fine for personal use |

**The inactivity pause is the most likely issue for personal use.** If the project gets paused, the first request after waking takes ~30 seconds. Upgrade to Supabase Pro ($25/month) if this becomes a real product or the pause becomes irritating.

### TrueLayer Limits

| | Sandbox | Live |
|---|---|---|
| Cost | Free | Revenue share or monthly contract |
| Banks | Fake test banks only | 95%+ UK banks |
| Compliance | None | FCA registration required if handling other people's data |

Going live with real bank data for other users requires **FCA (Financial Conduct Authority) registration** as an AISP (Account Information Service Provider). This is significant compliance overhead — not a blocker for personal use but a major consideration before opening this to other users.

### PWA Limitations

- **iOS Safari PWA support is weaker than Android** — push notifications only arrived on iOS in 2023 and still have edge cases
- **No native biometric auth** (Face ID / Touch ID) in a PWA — requires Capacitor wrapper to unlock this
- **App Store distribution** requires Capacitor — planned for Phase 5 but not blocking

### What Is Not a Limitation

React + TypeScript + Supabase powers production apps at significant scale. The frontend stack will never be the bottleneck. These tools are used by large engineering teams in production — scalability of the language and framework is not a concern.

---

## Upgrade Path (If This Becomes a Product)

No rewrite required at any stage — just tier upgrades and an added API layer:

```
Phase: Personal (current)
├── Supabase Free
├── Vercel Free
└── TrueLayer Sandbox

Phase: Small Product
├── Supabase Pro ($25/mo) — removes inactivity pause, more storage
├── Vercel Pro ($20/mo) — custom domains, analytics
├── TrueLayer Live — requires FCA AISP registration
└── HaveIBeenPwned paid tier — higher rate limits

Phase: Scaled Product
├── Supabase dedicated instance — no shared infrastructure
├── Vercel Enterprise
├── TrueLayer enterprise contract
└── Dedicated API layer added (see below)
```

---

## Architectural Decision: API Layer

Currently all logic runs in React talking directly to Supabase. This is correct for personal use. If the app ever scales, a dedicated API layer should sit between the frontend and database for:

- Granular rate limiting per user
- Complex business logic that should not live client-side
- TrueLayer webhook handling (TrueLayer pushes transaction updates via webhooks — these need a server-side receiver)
- Background sync jobs (re-fetching transactions on a schedule)

**The migration path uses Supabase Edge Functions** — serverless functions built into Supabase, no separate server required. To make this migration easy when the time comes:

- Keep all business logic in dedicated service files under `/src/lib/` — not inside React components
- Never put data transformation or categorisation logic directly in a component
- Structure service files so they can be lifted into Edge Functions with minimal changes

Example structure to follow:

```
src/
└── lib/
    ├── transactions.ts      ← sync, categorise, fetch logic
    ├── budgets.ts           ← budget calculation logic
    ├── categorisation.ts    ← Layer 1 + Layer 2 engine
    ├── truelayer.ts         ← TrueLayer API calls
    └── supabase.ts          ← Supabase client initialisation
```

This means if we ever move to Edge Functions, we copy a service file across — not refactor the entire app.

---

## TrueLayer Webhook Readiness

TrueLayer can push transaction updates in real time via webhooks rather than requiring the app to poll. This is the right architecture for a real product. For now we will poll on app load, but the service layer should be structured so webhook handling can be added without restructuring the categorisation or storage logic.

When building the TrueLayer integration in Phase 3, document clearly:
- Where polling happens
- What a webhook receiver would replace
- How to register a webhook endpoint with TrueLayer

---

## Theme & UI

> This theme is a starting point for a functional prototype. It is subject to change — do not over-engineer styling. Priority is a working, readable UI that functions well on mobile.

### Design Philosophy
- **Dark mode default** — financial dashboards read better on dark; numbers and charts pop; feels premium
- **Mobile-first, thumb-friendly** — design for 390px base width, scale up
- **Clarity over decoration** — large readable numbers, instant visual feedback, no unnecessary animation
- **Minimum tap target 44px** — no tiny buttons; everything usable one-handed

### Colour Palette

Configure once in `tailwind.config.ts` — every component uses these tokens, never hardcoded hex values in components:

```typescript
// tailwind.config.ts
theme: {
  extend: {
    colors: {
      background: '#0F1117',   // near black — app background
      surface:    '#1A1D27',   // card and modal backgrounds
      border:     '#2A2D3A',   // subtle dividers
      primary:    '#6366F1',   // indigo — primary actions, active states
      success:    '#10B981',   // green — under budget, positive
      warning:    '#F59E0B',   // amber — approaching limit
      danger:     '#EF4444',   // red — over budget, errors
      textPrimary:   '#F9FAFB', // near white — headings, numbers
      textSecondary: '#9CA3AF', // muted grey — labels, subtitles
    }
  }
}
```

These colours intentionally match the budget bucket seed data for visual consistency.

### Key Screens (Prototype Minimum)

Build these ten screens to reach a testable prototype. No more, no less:

```
1.  Login                    — email + password entry
2.  MFA setup                — QR code + confirm 6-digit code (first time only)
3.  MFA entry                — 6-digit code entry (every login)
4.  Backup codes             — display and confirm saved (shown once on MFA enrolment)
5.  Dashboard                — budget buckets as progress bars, savings goal summary
6.  Transactions list        — scrollable feed, category badge on each item
7.  Transaction detail       — edit category, apply merchant rule
8.  Budget bucket detail     — spent vs limit, transaction breakdown
9.  Savings goal             — target, current, monthly contribution, projected date
10. Settings                 — connected accounts, disconnect bank, sign out all devices
```

### UI Component Rules

- Budget buckets displayed as **progress bars** — visual fill shows % of monthly limit used
- Colour of progress bar changes dynamically: success → warning → danger as spend increases
- Transaction list uses **swipe gesture** to quick-categorise (swipe right = confirm category, swipe left = change)
- Primary actions always **anchored to bottom of screen** — thumb reach on mobile
- Numbers displayed **large and bold** — the app is about money, make it readable at a glance
- Empty states must be **helpful** — tell the user what to do, not just "no data"

### Prototype Readiness Checklist

The prototype is ready when a user can:

```
✅ Sign up and enrol MFA
✅ Save and confirm backup codes
✅ Log in with MFA on a phone
✅ See budget buckets and progress on dashboard
✅ View and re-categorise a transaction
✅ View savings goal progress
✅ Connect a bank account (TrueLayer sandbox)
✅ Sign out
```

Styling does not need to be perfect. It needs to be functional and not broken.

---

## MFA Backup Codes

Backup codes are the recovery mechanism if a user loses access to their authenticator app. **Must be built into the MFA enrolment flow from day one — do not retrofit later.**

### How They Work

```
User completes MFA enrolment (scans QR, confirms 6-digit code)
        ↓
App generates 10 single-use backup codes
        ↓
Display codes once — "Save these somewhere safe"
User must tick "I have saved my codes" to proceed
        ↓
Codes stored in DB as bcrypt hashes (never plaintext)
        ↓
If user loses authenticator app:
Enter a backup code instead of 6-digit TOTP
Code is consumed (single use) and deleted from DB
User is logged in and prompted to re-enrol MFA immediately
```

### Database Schema Addition

```sql
-- Backup codes (hashed, single use)
mfa_backup_codes
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  code_hash text        -- bcrypt hash of the backup code, never plaintext
  used boolean DEFAULT false
  used_at timestamptz
  created_at timestamptz

-- RLS
CREATE POLICY "select_own_backup_codes" ON mfa_backup_codes
FOR SELECT TO authenticated
USING ((select auth.uid()) = user_id);

CREATE POLICY "update_own_backup_codes" ON mfa_backup_codes
FOR UPDATE TO authenticated
USING ((select auth.uid()) = user_id);

CREATE INDEX idx_backup_codes_user_id ON mfa_backup_codes(user_id);
```

### Code Generation Rules
- Generate exactly **10 codes** on MFA enrolment
- Format: `XXXX-XXXX-XXXX` — readable, copyable
- Store as **bcrypt hashes** — treat like passwords, never store plaintext
- Each code is **single use** — mark as used immediately on consumption, do not allow reuse
- When fewer than **3 codes remain**, warn the user in settings to regenerate
- User can regenerate all codes from settings — this invalidates all previous codes

### UI Requirements for Backup Codes Screen
- Display all 10 codes clearly, monospace font
- "Copy all codes" button
- Checkbox: "I have saved these codes in a safe place"
- Proceed button disabled until checkbox is ticked
- Warning: "These codes will not be shown again"
- In Settings: show count of remaining codes, option to regenerate

---

## Admin Portal (Placeholder)

> Not built in Phase 1-4. Design the database and permission structure now so it can be added cleanly in Phase 5 without restructuring the app.

### When It Is Needed
- App has multiple users
- Users need a self-service MFA reset that does not require Supabase dashboard access
- A support workflow is needed beyond "go into Supabase and fix it manually"

### For Now (Personal Use)
MFA reset is handled directly via the Supabase dashboard:
```
supabase.com → Authentication → Users → [user] → Remove MFA factors
```
This is the documented fallback until the admin portal is built.

### Planned Admin Portal Screens (Phase 5)

```
Admin portal (separate login, separate MFA, ideally IP-restricted):
├── User list
│   ├── Search by email
│   ├── Filter by status (active, locked, MFA not enrolled)
│   └── User count summary
├── User detail
│   ├── Reset MFA (removes factor, forces re-enrolment on next login)
│   ├── Regenerate backup codes (and notify user by email)
│   ├── Force logout all sessions
│   ├── Disable / re-enable account
│   └── View security event log for this user
├── Security event log
│   ├── All users combined view
│   ├── Filter by event type
│   └── Filter by date range
└── System health
    ├── Connected accounts count
    ├── Last TrueLayer sync timestamps
    └── Failed sync alerts
```

### Admin Security Requirements (When Built)

- **Completely separate auth flow** — admin login is not the same as user login
- **Admin MFA is mandatory** — same TOTP requirement, no exceptions
- **IP restriction** — admin portal should only be accessible from known IPs if possible
- **All admin actions logged** — every MFA reset, account disable, session revoke written to security_events with admin user ID
- **Principle of least privilege** — admin can reset MFA and manage accounts but cannot view transaction data or bank connections
- **No admin backdoor in user-facing app** — admin portal is a completely separate route/deployment

### Database Additions Needed for Admin (Design Now, Build Later)

```sql
-- Admin users (completely separate from regular users)
admin_users
  id uuid PRIMARY KEY
  email text UNIQUE
  mfa_enabled boolean DEFAULT true
  created_at timestamptz
  last_login timestamptz

-- Admin action log
admin_events
  id uuid PRIMARY KEY
  admin_user_id uuid REFERENCES admin_users
  target_user_id uuid REFERENCES users
  action text           -- "mfa_reset", "account_disabled", "session_revoked", "backup_codes_regenerated"
  reason text           -- optional note from admin
  created_at timestamptz
```

---

## Hosting & Caching

### Vercel — What It Handles Automatically
Vercel is not just a host — it is a full global delivery platform. Static React files (JS, CSS, images) are served from a CDN with 100+ edge locations worldwide. Zero configuration required. Fast from anywhere, not just the UK.

### PWA Service Worker Caching Strategy

A service worker intercepts all network requests and applies a caching strategy per data type. This makes the app feel instant and work offline for reading.

| Data | Strategy | Reasoning |
|---|---|---|
| App shell (HTML/CSS/JS) | Cache first | Always loads instantly, even offline |
| Budget buckets | Cache first, background refresh | Rarely changes mid-session |
| Last 30 days transactions | Network first, fallback to cache | Needs to be fresh but readable offline |
| Savings goal | Cache first, background refresh | Changes infrequently |
| User settings | Cache first | Almost never changes |
| Auth tokens | Never cache | Security — must never persist in cache |
| TrueLayer connections | Never cache | Must always be live |
| MFA flows | Never cache | Must always hit network |

**Offline behaviour:** The app loads and displays cached data when offline. Transaction sync and bank connections require a live connection. The UI must clearly indicate when it is showing cached data and when it last synced.

---

## Push Notifications

### Technical Implementation
- **Web Push API** — works on Android Chrome and all desktop browsers by default
- **iOS** — works from iOS 16.4+ but only when the PWA is installed to the home screen
- **Trigger mechanism** — Supabase Edge Functions or database webhooks fire notifications server-side
- **Two channels for security alerts** — email AND push, never just one

### Notification Types

```
Security (mandatory — cannot be disabled by user)
├── New login from unrecognised device or location
├── Bank connection requires re-authentication
├── MFA backup codes running low (2 or fewer remaining)
└── Account password changed

Budget & Spending (per-bucket, fully customisable — see below)
├── Approaching budget threshold (user-defined % per bucket)
├── Budget exceeded
└── Weekly/monthly spending summary

Transaction Alerts (global or per-account)
├── New transaction received
├── Transaction over user-defined amount threshold
└── Unusual spending pattern detected

Savings
├── Monthly progress update
├── Milestone reached (25%, 50%, 75%, 100% of goal)
├── Ahead of / behind target
└── Monthly contribution reminder
```

---

## Per-Bucket Notification Settings

Each budget bucket has its own notification configuration. Global settings are just defaults — every bucket can override them individually.

### Per-Bucket Settings Schema

```sql
-- Notification settings per budget bucket
budget_notifications
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  budget_id uuid REFERENCES budgets

  -- Threshold alert (e.g. "warn me at 80%")
  threshold_enabled boolean DEFAULT true
  threshold_percent integer DEFAULT 80    -- user sets this per bucket, 1-99
  threshold_notified_at timestamptz       -- prevent repeated alerts in same period

  -- Exceeded alert
  exceeded_enabled boolean DEFAULT true
  exceeded_notified_at timestamptz

  -- Weekly summary
  weekly_summary_enabled boolean DEFAULT false

  -- Channels
  notify_push boolean DEFAULT true
  notify_email boolean DEFAULT false

  created_at timestamptz
  updated_at timestamptz

-- RLS
CREATE POLICY "select_own_budget_notifications" ON budget_notifications
FOR SELECT TO authenticated
USING ((select auth.uid()) = user_id);

CREATE POLICY "update_own_budget_notifications" ON budget_notifications
FOR UPDATE TO authenticated
USING ((select auth.uid()) = user_id);

CREATE INDEX idx_budget_notifications_user_id ON budget_notifications(user_id);
CREATE INDEX idx_budget_notifications_budget_id ON budget_notifications(budget_id);
```

### UI — Per-Bucket Notification Panel

Each budget bucket detail screen has a Notifications section:

```
[Treats budget — Notifications]

Alert threshold
[✅] Warn me when I reach [75]% of this budget
     ↑ user editable — slider or number input, 1-99%

[✅] Alert me when I exceed this budget

[  ] Weekly summary for this bucket

Channels
[✅] Push notification
[  ] Email

[Save notification settings]
```

The threshold field is fully editable per bucket. Examples of why this matters:
- Treats: warn at 70% — want to know early, it is non-essential
- Groceries: warn at 90% — essential spending, less aggressive warning
- Savings: warn at 50% — flag if savings contribution is falling behind mid-month
- Rent & Housing: disable threshold entirely — fixed cost, no point alerting

### Default Thresholds on Bucket Creation

When a new budget bucket is created, seed its notification settings with sensible defaults based on the `is_essential` flag:

| Bucket type | Default threshold | Exceeded alert | Weekly summary |
|---|---|---|---|
| Essential (rent, bills) | 95% | Yes | No |
| Non-essential (treats, shopping) | 75% | Yes | No |
| Savings | 50% | Yes | Yes |

User can change any of these immediately after creation.

### Notification Cooldown Logic

Prevent notification spam — once a threshold alert fires for a bucket in a given budget period, do not fire it again until:
- The budget period resets (new month / new pay cycle)
- The user manually resets it from settings
- The spending drops back below threshold and crosses it again

Store `threshold_notified_at` per bucket per period to enforce this.

---

## User Settings

### Notification Preferences (Global Defaults)

Global settings apply to all buckets unless overridden at bucket level:

```
Global notification defaults
├── Default threshold — [80]%  ← applied to new buckets on creation
├── Push notifications — enabled / disabled globally
├── Email notifications — enabled / disabled globally
├── Quiet hours — [22:00] to [07:00] — no push during these hours
├── Weekly spending summary — Monday morning digest
└── Security alerts — always on, cannot be disabled
```

### Display & Preferences

```
Display
├── Currency — GBP (default, future-proofing for multi-currency)
├── Week starts on — Monday / Sunday
├── Date format — DD/MM/YYYY (UK default)
├── Default dashboard view — Monthly / Weekly / Annual
├── Show pence — Yes / Round to nearest pound
└── Theme — Dark (default) / Light / System
```

### Budget Behaviour

```
Budget behaviour
├── Budget period — Monthly (default) / Weekly / Custom
├── Salary date — day [__] of month
│   └── Budget period resets on this date, not 1st of month
│   └── e.g. paid on 25th → budget month runs 25th → 24th
├── Roll over unspent budget — Yes / No
│   └── e.g. £40 unspent in Treats — does it carry to next month?
└── Exclude transfers from budget tracking — Yes (default)
```

**Salary date is critical** — the budget period must follow the user's pay cycle, not the calendar month. If paid on the 25th, "this month" means 25th to 24th. Most budgeting apps get this wrong. Build it correctly from day one.

### Privacy & Data

```
Data & Privacy
├── Export all data — CSV download
├── Delete transaction history — with confirmation
├── Revoke all bank connections — disconnects TrueLayer, deletes tokens
└── Delete account — full wipe with confirmation and 7-day grace period
```

---

## Phase 5 Additions (Note Now, Build Later)

### Home Screen Widget
Once Capacitor is added, iOS and Android support home screen widgets. A small widget showing remaining budget or savings progress on the home screen is genuinely useful. Design the API response shape now to be widget-friendly (single lightweight summary endpoint).

### Biometric Login
After initial MFA enrolment, subsequent logins can use Face ID / Touch ID via Capacitor as a convenience layer. The full session security remains in place — biometrics just replace typing password + TOTP for returning users on trusted devices. Flag the device as trusted after first biometric login; require full MFA again if the device changes.

---

## Transaction Sync Frequency

### The Honest Answer on Background Sync

Do not use a fixed polling interval like "every 5 minutes." Here is why:

Chrome controls periodic background sync based on a site engagement score. A sync event will not fire at all unless the engagement score is greater than zero, and the score affects how frequently syncs happen — ensuring only actively used apps sync in the background. You cannot guarantee a 5-minute interval — the browser decides based on battery, connectivity, and how often the user actually uses the app.

iOS does not support background sync at all. On iOS, the correct strategy is to cache API responses so users can browse content without a connection, and sync when the app is opened.

### Sync Strategy (By Trigger)

| Trigger | Action | Why |
|---|---|---|
| App opened / foregrounded | Full sync — fetch latest transactions | Primary sync mechanism, works on all platforms |
| Returned to app after 10+ min away | Full sync | User likely expects fresh data |
| Periodic background sync (Android/desktop) | Light sync — last 24hrs only | Browser-managed, battery-safe |
| Manual pull-to-refresh | Full sync | User explicitly requested it |
| New push notification received | Targeted sync — fetch that transaction only | Surgical, minimal data |
| iOS (any background trigger) | No background sync — sync on open only | iOS limitation, handled gracefully |

### What "Full Sync" Means

Do not re-fetch all transaction history every time. Sync incrementally:

```
Store last_synced_at timestamp per account
        ↓
On sync: fetch only transactions since last_synced_at
        ↓
Merge with existing local data
        ↓
Update last_synced_at
```

A typical sync call fetches maybe 5-20 new transactions — tiny payload, fast, battery-friendly.

### Data Usage Guardrails

- Check `navigator.connection.saveData` — if the user has enabled data saver mode, skip background sync entirely and only sync on explicit open or manual refresh
- Keep sync payloads minimal — fetch transaction metadata only, not full merchant data, on background syncs
- Batch multiple account syncs into a single call where TrueLayer supports it

### Sync Status UI

Always show the user when data was last synced:

```
"Last updated: 2 minutes ago"  ← shown on dashboard
"Last updated: 3 hours ago — tap to refresh"  ← shown when stale
"Offline — showing cached data from earlier today"  ← shown offline
```

---

## Error Handling

> Errors are inevitable. How they are handled defines whether users trust the app. Every error state must be defined, designed, and implemented — never left as an afterthought.

### Core Principle

Always provide context, cause, and solution in error messages. For example: "Unable to save — file size exceeds 5MB. Try compressing the image." — not just "Error."

The best error message is the one that never shows up. It is always best to prevent errors from happening in the first place by guiding users in the right direction ahead of time.

Every error message must answer three questions:
1. **What happened?** — plain English, no jargon
2. **Why did it happen?** — brief, honest, not blaming the user
3. **What can they do?** — a clear action, not just "try again"

### Error Message Rules

- Never show raw error codes, stack traces, or technical messages to the user — log these server-side only
- Never blame the user — "Something went wrong" not "You entered invalid data"
- Always offer a recovery action — a button, a link, a next step
- Match the severity to the presentation — minor errors = inline toast; critical errors = modal or full screen
- Security errors must never reveal why they failed — "Incorrect email or password" not "Email not found" (prevents enumeration attacks)

### Error Categories & Presentation

**Inline validation (before submission)**
```
Field goes red immediately
Short message below field
"Enter a valid email address"
No modal, no toast — stays in context
```

**Toast notifications (minor, recoverable)**
```
Slides in from bottom — 3 seconds — auto dismisses
Used for: sync failed, notification permission denied, copy to clipboard success
"Couldn't sync — tap to retry" [Retry]
Colour: warning amber for soft errors, danger red for failures
```

**Banner (persistent, needs action)**
```
Sits below header, stays until resolved
Used for: bank connection expired, offline mode, MFA backup codes low
"Your Lloyds connection needs refreshing" [Reconnect]
Dismissible only after action is taken
```

**Modal (blocking, critical)**
```
Full overlay, requires user decision
Used for: session expired, account security event, destructive action confirmation
"Your session has expired — please log in again" [Log in]
Cannot be dismissed without taking action
```

**Full screen error (app-level failure)**
```
Replaces screen content entirely
Used for: complete load failure, no internet on first open, fatal auth error
Friendly illustration, clear message, single action button
"We couldn't load your data. Check your connection and try again." [Try again]
```

### Specific Error Scenarios — All Must Be Handled

| Scenario | Presentation | Message | Action |
|---|---|---|---|
| Wrong password | Inline | "Email or password incorrect" | None — stay on form |
| Wrong MFA code | Inline | "That code didn't work — check your app and try again" | None — stay on form |
| Expired MFA code | Inline | "That code has expired — your authenticator generates a new one every 30 seconds" | None |
| Lost internet mid-session | Banner | "You're offline — showing your last synced data" | Dismiss |
| Bank connection expired | Banner | "Your Lloyds connection needs refreshing to sync new transactions" | Reconnect |
| TrueLayer sync failed | Toast | "Couldn't fetch new transactions — will retry when you next open the app" | Retry |
| Session timed out | Modal | "You've been logged out after 15 minutes of inactivity" | Log in |
| Budget limit exceeded | Toast (success-adjacent) | "You've gone over your Treats budget this month" | View budget |
| Backup codes low | Banner | "You only have 2 backup codes left — generate new ones in Settings" | Go to Settings |
| Account deletion | Modal | "Are you sure? This permanently deletes all your data and cannot be undone." | Confirm / Cancel |
| Server error (500) | Full screen | "Something went wrong on our end — we're looking into it. Try again in a moment." | Retry |
| First open, no internet | Full screen | "You need an internet connection to set up the app" | Retry |

### Error Logging (Backend)

All errors must be logged server-side with:
- Timestamp
- User ID (if authenticated)
- Error type and code
- Screen / action where it occurred
- Device / browser info
- Never log: passwords, tokens, full account numbers, MFA codes

---

## Loading States

### Philosophy

Loading states should be honest, fast, and occasionally delightful. The app should never feel frozen or broken — always communicate that something is happening.

### Approach: Skeleton Screens First, Witty Copy Second

- **Skeleton screens** are the primary loading pattern — grey placeholder shapes that match the layout of the content loading. Feels fast, reduces perceived wait time, never jarring.
- **Witty loading copy** is used for longer waits (bank sync, first load) where a skeleton screen alone feels too long. Short, personality-driven, never corporate.

### Loading Copy Examples (Claude-style, finance-themed)

Use these for TrueLayer sync screens, first app load, and any operation taking more than 1.5 seconds:

```
"Counting your pennies..."
"Asking your bank nicely..."
"Wrangling transactions..."
"Teaching spreadsheets who's boss..."
"Doing maths so you don't have to..."
"Bribing the bank API..."
"Almost there — just moving some numbers around..."
"Your data is on its way — probably stuck in traffic..."
"Connecting to the mothership..."
"Crunching numbers with enthusiasm..."
```

Rotate these randomly — never show the same one twice in a row.

### Loading Patterns by Context

| Context | Pattern | Notes |
|---|---|---|
| Dashboard initial load | Skeleton screen | Match layout of budget buckets and transaction list |
| Transaction list | Skeleton rows | 5-6 placeholder rows while loading |
| Bank sync (TrueLayer) | Spinner + witty copy | Can take 3-8 seconds — needs entertainment |
| Saving a setting | Inline spinner on button | Button disabled, spinner replaces icon |
| Category change | Optimistic update | Apply immediately, revert on failure |
| MFA code submission | Inline spinner | Disable input and button, show spinner |
| First ever app load | Full screen with logo + copy | One-time experience, can be more dramatic |

### Optimistic Updates

For fast interactions like re-categorising a transaction or toggling a notification setting — apply the change immediately in the UI and sync to the backend in the background. If the backend call fails, revert the UI and show a toast explaining what happened. This makes the app feel instant.

---

## Onboarding & Tutorial

### Welcome Screen (First Boot Only)

Shown once, on first ever launch. Never shown again after completion.

```
Screen 1 — Welcome
[App logo / name]
"Your money, finally making sense."
[Create account]  [I already have an account]
```

### New User Flow

```
Create account (email + password)
        ↓
MFA setup — "Let's secure your account"
QR code + confirm 6-digit code
        ↓
Backup codes — "Save these somewhere safe"
Display codes + confirm saved checkbox
        ↓
Tutorial prompt — "Want a quick tour?"
[Show me around]  [I'll figure it out]  (skippable)
        ↓
Tutorial (if chosen) — see below
        ↓
Connect your first bank — "Let's link a bank account"
[Connect a bank]  [Skip for now]
        ↓
Set your first budget — guided bucket setup
[Set up budgets]  [Skip for now]
        ↓
Dashboard — app ready
```

### Returning User Flow (Already Has Account)

```
Log in screen
        ↓
MFA entry
        ↓
Tutorial prompt — "Would you like a tour of the app?"
[Yes please]  [No thanks]  (only shown once)
        ↓
Dashboard
```

### Tutorial Content

Short, swipeable cards. Maximum 8 screens. Skippable at any point. Completable in under 2 minutes.

```
Card 1 — Dashboard
"This is your dashboard. Your budget buckets show how much you've spent vs your limit this month."

Card 2 — Budget Buckets
"Each bucket tracks a spending category. The bar fills as you spend. Green = good, amber = getting close, red = over budget."

Card 3 — Customising Buckets
"Tap any bucket to see your transactions inside it, edit the monthly limit, or change your notification settings for that bucket."

Card 4 — Transactions
"Every transaction from your connected bank appears here. We categorise them automatically — but you can always change the category."

Card 5 — Merchant Rules
"Changed McDonald's to Treats? We'll remember that. Every future McDonald's transaction goes straight to Treats — no manual work."

Card 6 — Salary Date
"Set your salary date in Settings and your budgets reset on payday — not the 1st of the month. Much more useful."

Card 7 — Savings Goal
"Track your house deposit or any savings goal. Set a target, a monthly contribution, and we'll show you when you'll hit it."

Card 8 — Notifications
"Each budget bucket has its own notification settings. Set the threshold that makes sense for you — 80% for Treats, 95% for Groceries."

[Done — take me to the app]
```

### Help Section (In Settings)

A permanent help resource that mirrors the tutorial content but in a searchable, reference format. Accessible any time from Settings → Help.

```
Settings → Help
├── Getting started
│   ├── How to connect a bank
│   ├── Setting up your first budgets
│   └── Setting your salary date
├── Transactions
│   ├── How categorisation works
│   ├── Changing a transaction category
│   └── Setting merchant rules
├── Budgets & notifications
│   ├── Creating and editing budgets
│   ├── Setting notification thresholds per bucket
│   └── Understanding the budget period
├── Savings goals
│   ├── Creating a savings goal
│   └── Tracking progress
├── Security
│   ├── About MFA and why it's required
│   ├── Using backup codes
│   └── Managing connected banks
└── Re-run tutorial
    └── Takes user back through the 8-card tutorial
```

Every help article should be short — 3-5 sentences max. Link to the relevant screen where possible. No walls of text.

---

## Push Notification Architecture — How It Actually Works

> This section corrects a common misconception. Threshold notifications ("you've used 80% of Treats") cannot come from the client or from caching. They must come from the server. This changes the Phase 3 architecture slightly.

### The Problem With Client-Side Notifications

The phone cannot calculate budget thresholds when the app is closed. Caching is read-only — it stores data for display, it does not compute anything. The PWA cannot run logic in the background reliably, especially on iOS.

### The Correct Flow

```
User spends £8 at McDonald's
        ↓
TrueLayer detects the transaction
        ↓
TrueLayer fires a webhook → Supabase Edge Function
(this happens in real time, server-side, app does not need to be open)
        ↓
Edge Function stores the new transaction in the DB
        ↓
Edge Function recalculates totals for all affected budget buckets
        ↓
Has any bucket crossed its notification threshold?
        ↓
Yes → Edge Function fetches user's Web Push subscription from DB
      Edge Function fires push notification via Web Push Protocol
        ↓
Phone OS delivers the notification
App does not need to be running at all
        ↓
User taps notification → app opens → cached data already fresh
(Edge Function already stored the transaction, so the app loads instantly)
```

This is exactly how Monzo, Emma, and Snoop deliver real-time spending alerts. The bank pings their server, their server does the maths, their server pushes the notification.

### Two Mechanisms Coexisting

Polling and webhooks serve different purposes and both are needed:

| Mechanism | Trigger | Used For |
|---|---|---|
| **Polling** (on app open) | User opens the app | Dashboard refresh, transaction history, balance display |
| **Webhooks** (server-side) | TrueLayer fires on new transaction | Threshold notifications, large transaction alerts, unusual spending |

Do not replace one with the other — they complement each other. Polling keeps the UI fresh when the user is actively using the app. Webhooks power notifications when they are not.

### Web Push Subscription Flow

```
User opens app for first time
        ↓
App requests notification permission from browser
        ↓
User grants permission
        ↓
Browser generates a unique push subscription object for this device
(contains endpoint URL + encryption keys — unique per device per browser)
        ↓
App sends subscription to Supabase → stored in push_subscriptions table
        ↓
Later: Edge Function fetches subscription, sends push via Web Push Protocol
        ↓
Phone OS delivers notification regardless of app state
```

### Database Additions

```sql
-- Web Push subscriptions (one per device per user)
push_subscriptions
  id uuid PRIMARY KEY
  user_id uuid REFERENCES users
  endpoint text             -- unique push endpoint URL for this device
  p256dh text               -- encryption key
  auth text                 -- auth secret
  device_label text         -- e.g. "iPhone 15", "Chrome on MacBook" (user-friendly label)
  last_active timestamptz   -- update on each app open (prune stale subscriptions)
  created_at timestamptz

-- RLS
CREATE POLICY "select_own_subscriptions" ON push_subscriptions
FOR SELECT TO authenticated
USING ((select auth.uid()) = user_id);

CREATE POLICY "insert_own_subscriptions" ON push_subscriptions
FOR INSERT TO authenticated
WITH CHECK ((select auth.uid()) = user_id);

CREATE POLICY "delete_own_subscriptions" ON push_subscriptions
FOR DELETE TO authenticated
USING ((select auth.uid()) = user_id);

CREATE INDEX idx_push_subscriptions_user_id ON push_subscriptions(user_id);
```

### Edge Function Responsibilities

Create a dedicated Edge Function for each concern — do not put everything in one function:

```
supabase/functions/
├── truelayer-webhook/       ← receives webhook from TrueLayer, stores transaction
├── calculate-budgets/       ← recalculates bucket totals, checks thresholds
├── send-notification/       ← sends Web Push to a user's subscriptions
└── sync-transactions/       ← manual sync trigger (called from app on open)
```

**truelayer-webhook** flow:
```
Receive POST from TrueLayer
Verify webhook signature (TrueLayer signs all webhooks — always verify)
Store new transaction in DB
Call calculate-budgets for affected user
```

**calculate-budgets** flow:
```
Fetch all transactions for current budget period
Sum by budget bucket
Compare each bucket total against monthly_limit
Has any bucket crossed threshold_percent for the first time this period?
Check threshold_notified_at — has this already been notified this period?
If not yet notified → call send-notification → update threshold_notified_at
```

**send-notification** flow:
```
Fetch all push_subscriptions for user
For each subscription:
  Send Web Push message via web-push library
  If subscription returns 410 Gone → delete it (device unregistered)
  If subscription returns 429 → back off and retry
```

### iOS Limitation — Graceful Fallback

iOS does not support background sync but does support Web Push from iOS 16.4+ when the PWA is installed to the home screen. The server-side webhook approach works correctly on iOS for push notifications — the OS receives the push regardless of whether the app is running.

However, if the user has not installed the PWA to their home screen on iOS, push notifications will not work. Handle this gracefully:

- Detect iOS + not installed → show a subtle persistent banner: "Install this app to your home screen to receive spending alerts"
- Do not block any functionality — just educate
- Fall back to email notifications for threshold alerts if push is unavailable

### Webhook Security

TrueLayer signs every webhook with a signature in the request headers. Always verify this before processing:

```typescript
// In truelayer-webhook Edge Function
const signature = req.headers.get('tl-signature')
const isValid = verifyTrueLayerSignature(signature, req.body, TRUELAYER_WEBHOOK_SECRET)
if (!isValid) return new Response('Unauthorised', { status: 401 })
```

Never process a webhook that fails signature verification. Store the TrueLayer webhook secret as a Supabase Edge Function secret, never in client-side code.

### Environment Variables — Updated

```env
# Supabase
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key        # server-side only

# TrueLayer
VITE_TRUELAYER_CLIENT_ID=your_truelayer_client_id
TRUELAYER_CLIENT_SECRET=your_truelayer_secret          # server-side only
VITE_TRUELAYER_REDIRECT_URI=http://localhost:5173/callback
TRUELAYER_WEBHOOK_SECRET=your_webhook_signing_secret   # server-side only — verify all webhooks

# Token encryption
TOKEN_ENCRYPTION_KEY=your_32_byte_key                  # server-side only

# Web Push (generate with web-push library)
VAPID_PUBLIC_KEY=your_vapid_public_key                 # safe in frontend
VAPID_PRIVATE_KEY=your_vapid_private_key               # server-side only
VAPID_SUBJECT=mailto:your@email.com                    # server-side only
```

### Phase 3 Build Order — Updated

```
Phase 3 — Bank Sync (updated to include webhook infrastructure)
├── TrueLayer sandbox integration
├── Account connection flow (OAuth redirect)
├── Transaction sync — polling on app open (sync-transactions Edge Function)
├── truelayer-webhook Edge Function (receives transactions server-side)
├── calculate-budgets Edge Function (threshold checking)
├── Web Push subscription registration on client
├── push_subscriptions table + RLS
├── send-notification Edge Function (Web Push delivery)
├── Layer 1 auto-categorisation engine
├── Layer 2 merchant rules engine
├── Transaction list UI with override capability
└── One-click bank disconnect with token revocation
```

