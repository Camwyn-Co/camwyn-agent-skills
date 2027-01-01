# Pre-Launch UX & Information Architecture Gate Rule

## Purpose
Ensures that before any user-facing feature, navigation rework, multi-step form flow, or route restructuring is declared complete or ready for human review, it passes a structured UX and Information Architecture (IA) audit using `website-audit`.

---

## 1. Activation Trigger

This gate activates automatically whenever an engineering task touches:
1. **Navigation & Wayfinding:** Sidenavs, breadcrumbs, footers, or cross-page links.
2. **Interactive Widgets & Onboarding:** Multi-step quizzes, interactive cards, filters, or calculators.
3. **Form & Data Intake Flows:** Inquiry forms, registration, checkout, intake sheets, or data-entry screens.
4. **Major Route Restructuring:** Reorganizing pages, adding new top-level sections, or landing page redesigns.

---

## 2. Gate Verification Protocol (`website-audit`)

Before submitting work to the user or closing the development milestone:

1. **Target Inspection:** Execute `website-audit` against the local development URL (e.g. `http://localhost:8080`, a local dev domain, or staging):
   ```text
   /website-audit <target-url> standard
   ```
2. **Severity Thresholds:**
   * **Critical (P0):** Broken submission paths, inaccessible keyboard traps, invisible tap targets, or content truncated off-screen. **Must be fixed immediately; blocks completion.**
   * **Serious (P1):** Confusing error recovery, missing field hints, contradictory navigation cues, or illegible contrast under focus. **Must be resolved before shipping.**
   * **Moderate / Minor (P2/P3):** Polishing visual hierarchy or micro-copy improvements. Documented as follow-up items if not addressed immediately.
3. **Verification Output:**
   Include a brief UX Audit Receipt in the final walkthrough or turn response confirming:
   * Tested journeys (e.g., *Desktop navigation, mobile burger menu, form submission with validation*).
   * 0 Critical / Serious usability defects.
