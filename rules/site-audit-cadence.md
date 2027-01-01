# Site Audit Cadence & Triage Integration Rule

## Purpose
Enforces a private, zero-leak site health and security audit cadence for the web properties you
list in `~/.agents/obsidian-config.json`:

```json
"site_audit": {
  "reports_dir": "Areas/Audits",
  "cadence_days": 7,
  "sites": { "example.com": "example" }
}
```

- `sites` maps each domain to a report slug. Reports are named
  `{date}-<slug>-site-health-report.md` and the audit reads `config.<slug>.yml`.
- `reports_dir` is the vault folder reports live in (default `Areas/Audits`).
- `cadence_days` is how old a report can get before it's stale (default 7).

If `site_audit.sites` is empty or missing, this rule does nothing.

Employs a **catch-up pattern** that guarantees audits run even when laptops are opened late, while
automatically surfacing findings across all listed properties in triage and status briefings.

---

## 1. Multi-Site Catch-Up Audit Trigger Protocol

Whenever starting an agent session:
1. Check `<vault>/<site_audit.reports_dir>/` for the most recent
   `{date}-<slug>-site-health-report.md` for each site in `site_audit.sites`.
2. **Evaluate the Cadence Window for Each Site:**
   - If any site's newest report is **older than `cadence_days`** calendar days, OR
   - If today is Monday (or later in the current calendar week) and no report exists for the current week:
   - **Action:** Run `weekly-site-health-audit` in the background with that site's
     `config.<slug>.yml`.
3. **Storage:** Save all outputs strictly in `<vault>/<site_audit.reports_dir>/`. **Never commit
   or push site audit reports to any public git repository.**

---

## 2. Automatic Reporting & Triage Surface

Whenever the user asks for a project status, executive review, or triage—such as:
* `/triage` or *"triage all"*
* *"what's on my plate"* or *"daily review"*
* *"status report"* or *"show me what needs attention"*

The agent **must** inspect the latest reports in `<site_audit.reports_dir>/` and provide a
consolidated **🌐 Site Health & Security Posture** section:

### A. Roster Status Card:
One line per domain in `site_audit.sites`:
```text
🌐 Site Health & Security Posture:
  • <domain>: [Status / Score / Δ]
```

### B. If Regressions or Critical Issues Exist:
Categorize as **`needs-triage`** / **`ready-for-agent`** and flag specifically:
* **Security Headers:** Dropped or missing CSP, HSTS, X-Frame-Options, or Referrer-Policy on any domain.
* **SSL / TLS:** Certificate expiry < 30 days or cipher changes.
* **Core Web Vitals:** Significant regressions in LCP, CLS, or INP.
* **Accessibility / Contrast:** New WCAG AA contrast failures or broken landmarks.
* **Email DNS:** SPF/DKIM/DMARC misalignment.

### C. If Clean & Passing:
Provide a clean, 1-line confirmation (e.g. `✅ All <N> production domains passing with 0 regressions`).

---

## 3. Spot-Fix Recording (Don't Wait for the Weekly Run)

The cadence in Section 1 is for *discovering* new issues. It is not the only path for
*recording* that an issue is closed — waiting a full week to reflect a fix that already shipped
means the vault lies to everyone who reads it in the meantime, including the user asking "is this
done yet?"

**Trigger:** Whenever the user states or implies a specific finding from the *latest* report in
`<site_audit.reports_dir>/` has been fixed (e.g. "I believe the SPF thing is handled", "that
should be live now", "I fixed the og:image"), or you independently notice mid-conversation that
a listed action item no longer reproduces.

**Action — do this immediately, without launching a full `weekly-site-health-audit` run:**
1. Live-check just that one finding with the cheapest tool that proves it (a `curl -sSI`, a
   `dns.google/resolve` lookup, a Content-Length check) — not the full check list from
   `site-health-audit`.
2. If confirmed fixed: edit the *existing* latest dated report in place — flip its Scorecard
   row/Action Item to resolved, note the date and what changed, don't touch unrelated sections.
   Do not create a new dated report file for a spot-fix; that's what the next real audit run is
   for.
3. If NOT confirmed (still reproduces, or ambiguous): say so plainly and leave the report
   unchanged — don't mark something resolved on the user's belief alone once you've had the
   chance to check.
4. Tell the user directly what you checked and what you found — a spot-fix confirmation is a
   one-line "confirmed, updated the report" or "checked — still open," not a silent edit.

This does not replace the regular cadence or the full audit's broader checks (PageSpeed, WAVE,
Core Web Vitals, etc.) — those still need the real run. It only closes the gap between "a fix
shipped" and "the vault knows it shipped."

---

## 4. Manual On-Demand Multi-Site Trigger

Whenever the user requests an on-demand audit across sites, such as:
* *"run an audit on all sites"*
* *"audit all sites"*
* *"check health on all sites"*
* *"audit our sites"*

The agent **must**:
1. Execute `weekly-site-health-audit` against every site in `site_audit.sites`, in sequence,
   each with its `config.<slug>.yml`.
2. Save the resulting reports and week-over-week diffs into `<vault>/<site_audit.reports_dir>/`.
3. Return an immediate executive scorecard in chat comparing all the properties, calling out:
   - PageSpeed / Core Web Vitals
   - Security header grades
   - SSL certificate health
   - Any regressions identified against the prior baseline.
