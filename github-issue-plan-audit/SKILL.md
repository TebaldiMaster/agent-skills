---
name: github-issue-plan-audit
description: >-
  Audits open and closed GitHub Issues ("on-going feature" and "planned feature")
  at every project update, release, or milestone to verify that execution matches
  every item in the approved user plan without dropped requirements or scope drift.
---

# GitHub Issue Plan Audit

Activate this skill at **every project update, milestone, pre-commit check, and release** on any project that uses `github-issue-lifecycle`.

## Mandatory Audit Procedure

1. **Fetch Active & Planned Issues:**
   ```bash
   gh issue list --repo <OWNER>/<REPO> --state all --limit 100 --json number,title,state,labels,body
   ```
2. **Cross-Check Plan vs Execution:**
   - For every issue labeled `"on-going feature"`:
     - Verify every checklist item and acceptance criterion in its `body` AND in the plan communicated to the user has actually been implemented across all required platforms/files.
     - Confirm progress comments exist and follow strict security hygiene (no secrets, private paths, personal emails, or internal private docs leaked).
   - For the current release/update scope:
     - Verify NO `"planned feature"` scheduled for the current version was accidentally skipped or left behind as `"planned feature"`.
     - Verify future-version `"planned feature"` issues were NOT prematurely altered unless explicitly scheduled.
3. **Report Gaps Before Finalizing / Shipping:**
   - If any planned checklist item or platform parity requirement is missing or incomplete, **do NOT close the issue as `solved`** and **do NOT treat the update as complete** — either finish the missing item immediately or report the exact gap to the user.
4. **Post-Verification Closure Confirmation:**
   - Confirm every finished issue for the release has `"solved"`, is `CLOSED`, and references the clean test/verification scope in a concise public-safe final comment.
