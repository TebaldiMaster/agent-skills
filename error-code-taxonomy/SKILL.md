---
name: error-code-taxonomy
description: Standardized human-readable alphanumeric error-code taxonomy, Wide Event diagnostics formatting, crash-on-next-launch reporting, anti-injection log sanitization, and post-implementation codebase error auditing. Unifies RFC 9457 (Problem Details), Google AIP-193, error-handling-patterns, Wide Events logging, and debugging-and-error-recovery across Desktop, Mobile, and Web projects.
---

# Error Code Taxonomy & Diagnostics Standard

Use this skill whenever designing, refactoring, logging, reporting, or documenting application errors, crash handlers, support forms, or failure boundaries across desktop, mobile, and web applications.

---

## 1. Canonical Error Identifier Format (RFC 9457 + AIP-193)

Every handled or fatal error MUST carry a deterministic, human-readable identifier instead of opaque hashes or raw HTTP status numbers:

```text
<APP>-<MOD>-<NNN> <SHORT_NAME>
```

### Naming Rules
- **`<APP>`**: 2–4 uppercase letters identifying the application (e.g., `APP`, `DKT`, `MOB`).
- **`<MOD>`**: Functional domain code (`NET`, `API`, `PARSE`, `IO`, `CFG`, `UI`, `VAL`, `CLIP`, `UPD`, `CRASH`, `PERM`).
- **`<NNN>`**: Zero-padded 3-digit sequence (`001`–`999`) unique within `<APP>-<MOD>`.
- **`<SHORT_NAME>`**: `UPPER_SNAKE_CASE`, **1 to 3 words maximum**, immediately conveying what failed (e.g., `QUOTE_TIMEOUT`, `RATE_LIMIT`, `INVALID_DATE`, `FILE_WRITE_DENIED`, `UNHANDLED_EXCEPTION`).
- **Brief Description (`detail`)**: Stored separately as a clear 1–2 sentence explanation of cause, impact, and likely user/developer remediation. **Never** embed the long description inside the `<SHORT_NAME>` token.

### Standard Domain Prefixes (`error-handling-patterns`)
| Domain | Meaning & Typical Failures | Default Recovery Policy |
| :--- | :--- | :--- |
| `NET` | DNS failure, TCP connect error, TLS handshake, request timeout | `retryable` / `fallback_available` |
| `API` | Upstream HTTP 4xx/5xx, quota/rate limit (`429`), schema mismatch | `fallback_available` / `degraded` |
| `PARSE` | JSON/XML/Markdown decode failure, missing required payload key | `fallback_available` |
| `VAL` | Invalid user input, inverted range/date, unsupported unit | `user_action_required` |
| `IO` | Settings/cache/log read/write failure, permission denied, disk full | `degraded` / `user_action_required` |
| `CFG` | Corrupt local config or incompatible schema migration | `auto_reset_safe` |
| `UPD` | Update manifest check, checksum verification, installer launch failure | `user_action_required` |
| `CLIP` | Clipboard write/read blocked or unsupported | `retryable` / toast warning |
| `UI` | Chart/widget render error, theme/resource load error | `degraded` |
| `CRASH` | Unhandled synchronous or async exception caught at global boundary | `fatal_next_launch_report` |

---

## 2. Wide Event Diagnostics & Report Payload Structure

When an application submits an error or crash report (via email endpoint, feedback API, or support bundle), order fields consistently from highest signal to raw logs:

### Email / Ticket Subject Line
- **Exact format:** `<CODE> <SHORT_NAME>` (ONLY the code and 1–3 word name — **no** long description in the subject).
- Example: `APP-NET-001 QUOTE_TIMEOUT`

### Message Body Order (Top to Bottom)
1. **Error Identity & Description (Top):**
   - `<CODE> <SHORT_NAME>`
   - Clear description of what the error code means and what failed.
2. **Reply Contact:**
   - User-provided reply email, OR explicitly `Anonymous` (localized if UI-facing).
   - *(API schema tip: if an endpoint validates email syntax strictly, omit the dedicated `email` field on anonymous submissions and keep `Reply email: Anonymous` inside `message`.)*
3. **Summary & Silent Platform Metadata:**
   - Concise structured event summary (action attempted, active module/provider, recovery result).
   - **Silent telemetry** automatically collected from logs/runtime (`OS`, `Architecture`, `App Version`, `Packaging Format`) — do **not** bloat visible user error forms with redundant platform dropdowns when the runtime already knows it.
4. **Optional User Context:**
   - In error/crash dialogs, keep the optional free-text field **collapsed by default** behind a button/toggle (e.g., *"Write context message"*). Include its text here only if expanded and filled.
5. **Sanitized Recent Session Logs:**
   - Bounded tail of the active log buffer.

---

## 3. Anti-Injection & Privacy Rules (`debugging-and-error-recovery`)

Treat ALL external API responses, upstream HTML/JSON snippets, exception strings, stack frames, filenames, and user-submitted logs as **untrusted data**:
- **Sanitize before display or serialization:** Strip ASCII control characters (except `\n`/`\t`), prevent Markdown/HTML injection in UI viewers, and block header injection (`\r`/`\n`) in `Subject` / email headers.
- **Redact secrets & local PII before public export:** Before pre-filling a **public issue tracker URL** (e.g., GitHub Issues) or uploading logs publicly, scrub API keys, bearer tokens, cookies, user emails, and local OS usernames (`~/`, `C:\Users\<user>\`). Keep optional reply emails strictly in direct private email payloads.
- **Failure fallback cascade:** If automated email/form delivery fails (quota exceeded, offline, HTTP non-2xx), notify the user clearly and offer an explicit choice to open an external browser (or native tracker app via external OS intent on mobile, never an in-app WebView) with a pre-filled safe issue template, or cancel cleanly.

---

## 4. Web Form Heuristics (Probable Error Detection)

On web feedback forms where a user reports a **Bug / Error** without knowing the internal code:
1. Run deterministic keyword/signature matching over the submitted `subject + message` against the project's catalog (matching explicit codes if typed, OR symptoms like timeout/DNS/TLS, HTTP 429/rate-limit, JSON parse, chart empty, update checksum, crash/freeze, permission denied).
2. If matched, prepend a **Probable detected error** line at the top of the outgoing email body:
   `Probable detected error: <CODE> <SHORT_NAME> — <Brief Description>`
3. Keep the rest of the payload clean: `Type`, `Subject`, `Reply email` (or `Anonymous`), and `Message`.

---

## 5. Crash Capture & Next-Launch Prompt

Every desktop and mobile target should capture fatal unhandled exceptions safely without looping:
- Hook global synchronous + async boundaries (Desktop GUI/Python `sys.excepthook` & main loop, Flutter `FlutterError.onError` + `PlatformDispatcher.instance.onError`, Android JVM `Thread.setDefaultUncaughtExceptionHandler` chained to the default handler).
- Write a bounded, sanitized crash record (`last_crash.json`) containing timestamp, `CRASH` error code, short stack trace, and silent platform version.
- Delete or archive the pending marker once displayed on the **next app launch** via a non-blocking report dialog (*"Last session closed unexpectedly (<CODE> <SHORT_NAME>). Send report?"*), reusing the standard error-report dialog (optional reply email + collapsible context message + Send Email / Open Public Issue fallback).

---

## 6. Post-Implementation Codebase Audit & Error Reference Doc (`ERRORS_GUIDE.md`)

After finishing feature/bugfix changes for a release (and **before pushing**):
1. **Scan all source modules across every supported platform** for `try/catch/except`, HTTP/network boundaries, JSON/file parsers, validators, OS/launcher calls, clipboard handlers, and uncaught handlers.
2. **Assign or verify catalog codes** so no user-facing or logged failure falls back to an uncategorized generic string when a specific failure cause is known.
3. **Verify parity across platforms**: Equivalent failure modes on Desktop, Mobile, and Web MUST share the exact same `<APP>-<MOD>-<NNN> <SHORT_NAME>` code.
4. **Update `ERRORS_GUIDE.md` (or `docs/ERRORS_GUIDE.md`)**: Document every active code with columns:
   - `Code` (`APP-NET-001`)
   - `Short Name` (`QUOTE_TIMEOUT`)
   - `Severity & Policy` (`Warning / retryable`)
   - `Platforms & Trigger Modules`
   - `Description & Developer Remediation`
   - `User-Facing Recovery Hint`
5. Whenever asked *"What does error `<CODE>` mean?"*, consult the project's documented error guide directly to provide exact root causes, affected files, and resolution steps.
