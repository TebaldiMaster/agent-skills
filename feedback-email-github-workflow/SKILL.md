---
name: feedback-email-github-workflow
description: >-
  Standardizes cross-platform Feedback, Error Reporting, and Next-Launch Crash
  Recovery across Desktop, Mobile, and Web projects using a developer-chosen
  HTTPS email form provider (Formspree, Web3Forms, Basin, Resend, or custom
  webhook), structured error taxonomies, 7-day log pruning, PII scrubbing, and
  external GitHub Issue fallback.
---

# Direct Email Feedback, Error & Crash Reporting Workflow Skill

Use this skill whenever implementing user **Feedback**, **Report Error**, **Crash Recovery**, or **Website Contact** features across Desktop, Mobile, and Web applications without relying on fragile `mailto:` desktop/mobile client launches.

## 1. Choose & Configure an Email Delivery Provider (First-Time Setup)

Because static websites and client apps cannot embed private SMTP passwords securely, guide the developer to pick a direct HTTPS form-to-email provider and point it to their own support inbox:

1. **Recommended Free/Easy Providers (ask the developer which they prefer or already have):**
   - **Formspree** (`https://formspree.io/f/<form_id>`) — zero backend required, works from desktop, mobile HTTPS clients, and browser `fetch()`.
   - **Web3Forms** (`https://api.web3forms.com/submit`) — access-key based HTML/JSON POST directly to your chosen email.
   - **Basin** / **Resend** / **Custom Serverless Relay** — for teams already operating a Cloudflare Worker, Vercel Edge Function, or transactional API.
2. **Developer Onboarding Steps (When Endpoint Is Not Yet Set):**
   - Prompt the developer to create an account/form at their chosen provider, **link their own notification email address**, and paste back only the public form endpoint URL (or ID) into the project configuration.
   - Inspect the provider's field validation rules carefully (for example, strict `email` schema validation requires omitting the `email` key when anonymous rather than sending literal strings like `"Anonymous"`).

## 2. Unified Payload Schema & Subject Rules

- **Separate Code Name vs User Subject:**
  - **In-App Error / Crash Reports:** Pair with [`error-code-taxonomy`](../error-code-taxonomy/SKILL.md) (`<PREFIX>-<CATEGORY>-<NNN>` + 1–3 word `SHORT_NAME`, documented in `ERRORS_GUIDE.md`). Set the email subject strictly to `<CODE> — <SHORT_NAME>`, then place the full description, platform/version (collected silently), optional reply contact (`Anonymous` if omitted), optional collapsible context note (**hidden behind a "Write context message" toggle**), and sanitized recent logs in the message body.
  - **Website Support Form:** Keep visible fields simple: Category (required), Reply Email (optional), Subject (required), Message (required), plus direct GitHub Issues links. Set the email subject to `<Category>: <Subject>`, and on Bug submissions pre-classify probable `<PREFIX>-<CATEGORY>-<NNN>` codes at the top of the message body.
- **CSP Security on Static Sites:** Allow the chosen endpoint domain in `connect-src` and `form-action` inside `<meta http-equiv="Content-Security-Policy">` and avoid any `mailto:` fallback unless explicitly requested.

## 3. Crash Recovery, 7-Day Log Pruning & GitHub Issue Fallback

1. **Global Crash Capture → Next-Launch Prompt:**
   - Capture unhandled exceptions cleanly before process termination into a local JSON crash artifact, then detect & consume it on next launch to ask whether the user wants to send the report cleanly.
2. **Dependent 7-Day Log Cleanup:**
   - Pair *"Save logs across sessions"* with a nested *"Delete logs after 7 days"* toggle right below it (enabled by default, disabled/dimmed when log persistence is turned off).
3. **External GitHub Issue Fallback Everywhere:**
   - Every error, crash, and feedback UI must also offer **Submit GitHub Issue**, opening `<REPO_URL>/issues/new` in the user's **external browser** or **native mobile GitHub app** (never an in-app browser) with pre-scrubbed logs (zero user emails, `/home/<user>/` paths, or `Bearer`/API tokens).
4. **Delivery Failure Contingency Prompt:**
   - On HTTP error, quota limit, timeout, or offline failure during email submission, display a confirmation modal (*"This email could not be sent. Would you like to submit a GitHub issue instead?"*):
     - **Yes:** Opens the redacted external GitHub Issue URL.
     - **Cancel:** Closes **both** the failure modal and the parent error/crash dialog cleanly.
