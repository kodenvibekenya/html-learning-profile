# Mastery check — HTML Project 1 — Learning profile

“Nailed it” is a three-gate decision. You must pass **all three** gates; a green automated run alone is not mastery.

## Gate 1 — Automated project checks

From the repository root, run:

```sh
node --test test/mastery.test.mjs
```

Every check must pass without skipping, deleting, or weakening a check.

- [ ] Document metadata includes a doctype, language, UTF-8 charset, viewport, and a descriptive title.
- [ ] The page has one h1, at least two h2 headings, and header, main, and footer landmarks.
- [ ] The profile includes an introduction, three unordered goals, a three-step ordered plan, and a descriptive email link.

These checks cover selected functional and structural criteria. They do **not** claim to judge visual quality, usability, or accessibility conformance.

## Gate 2 — Applicable manual browser and accessibility checks

- [ ] At 200% browser zoom, all content remains readable without overlap or clipped text.
- [ ] With author styles unavailable, the reading order and heading outline still make sense.
- [ ] Using only the keyboard, reach and activate the email link; its purpose is clear before activation.

Record the browser, viewport/zoom, input method, and any assistive technology used.

## Gate 3 — Explain back

Answer all three prompts in your own words. Each answer passes when it is accurate, points to concrete evidence in this project, and explains the reason or trade-off—not merely what a line says. A peer, mentor, or reviewer should ask one follow-up where an answer is unclear and record pass/revise for every prompt.

1. Why did you choose each landmark, and what content belongs in it?
2. Read your heading outline aloud. How does it describe the page without relying on font size?
3. What makes your email link text more useful than text such as ‘click here’?

## Evidence record

Keep this short record in an issue, pull request, or learning log:

- Commit checked:
- Automated command, date/time, and result:
- Manual check environment and result for each item (or the documented not-applicable reason):
- Explain-back reviewer and pass/revise result for prompts 1–3:
- Help, tools, examples, or references used:
- Remaining limitation or next improvement:

## Honest boundary

This is formative practice, not a certification or proof of independent authorship. The repository owner can edit both code and visible checks, so CI records evidence about one revision rather than guaranteeing mastery. Manual observations and explain-back review remain necessary, and no single project demonstrates complete accessibility or professional readiness.
