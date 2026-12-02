---
name: landing-cro-audit
description: "Audit a static HTML, Next.js or Astro landing page for conversion, mobile usability and on-page SEO. Score 18 checks and propose the three highest-priority patches."
---
# Landing CRO audit

Use this skill when asked to review or improve a landing page, diagnose a broken CTA, or prepare a page for launch. Keep the existing offer and brand unless changes are requested.

## Run the audit

1. Find the target route, implementation files and shared components. Identify the target visitor, offer and intended conversion. If a fact is missing, record the assumption and avoid rewriting pricing or claims from it.
2. For static HTML, open the file in a browser. For Next.js or Astro, use the repository's normal preview or build and inspect the rendered route. Record the viewport and keep source evidence separate from runtime observations.
3. Open [checklist-18.md](checklist-18.md) and execute C01–C18 in order. Read the visible first screen before scrolling. At 390 CSS px compare `document.documentElement.scrollWidth` to `clientWidth`, then follow the main CTA to its next state. Exercise the keyboard path without creating a purchase, booking or message.
4. Assign 0, 1, 2, N/A or Unverified to each row using the checklist. Report score as earned / maximum on scored rows and separately report coverage as scored / 18. For zero scored rows, report no score. Preserve proof and consent. Leave missing analytics or runtime evidence as Unverified.
5. Prioritize broken paths and blocked interactions first, then changes affecting the intended conversion, then polish. For each of up to three highest-priority fixes, provide a path and exact replacement or unified diff, with a before/after acceptance check.
6. When the user requests implementation, apply the selected patches in the owning component, then rerun the affected checks and include test evidence. Preserve form handlers, metadata ownership and analytics events. Otherwise return patches for review.

## Output

Use a table with `ID | Score | Evidence | Pass condition or fix`. Follow it with `Score and coverage`, `Up to three patches`, and `Unverified checks`. Include observed behavior and expected behavior for each patch. Describe impact as a hypothesis until measured.
