---
name: interface-redesign
description: >-
  Redesign every screen of an existing app against one documented design system,
  preserving behavior and proving it with screenshots. Use to restyle,
  modernize, or overhaul a whole interface.
---

# Redesign a whole application interface

Make every screen follow a coherent design direction that fits the product's
voice and the work each screen supports. Improve the experience while keeping
features, data, and contracts intact.

A redesign is complete when every in-scope screen and applicable state has
evidence that it follows the design system and preserves its contracts. A
screen that already conforms can stay as it is after verification. A good-looking
home page with unverified inner screens is a partial delivery.

## 1. Establish scope and authorization

Read the repository's agent instructions, README, decision log, testing policy,
and any existing design document. Confirm:

- the surfaces in scope (web, mobile, desktop, TUI) and the target sizes;
- whether behavior changes are allowed (default: no; visual and interaction
  quality only, plus fixes for defects found on the way, reported separately);
- the delivery path (branch, commit, PR, deploy) and what still needs approval.

## 2. Secure the design definition first

A redesign implements a design system; it does not invent one screen by screen.

- If an approved design document exists, read it fully and follow it.
- If none exists, or it is outdated, or the owner rejected the current look,
  run the `design-system-definition` workflow first. Compare distinct
  compositions with the same data on one representative screen, and prove
  the selected direction. Get the direction approved before scaling it
  across the app unless the owner explicitly delegated that decision.
  If that skill is not installed, follow the same order and record the result in
  the repository's documentation before touching every screen.

If a relative link to a companion skill is missing in a project-local
installation, load that skill by name and read the reference from its base
directory.

Do not skip the research and audit to save time; their absence is the most
common reason a redesign is rejected.

## 3. Inventory every screen and state

Build a table from the code and the running app, not from memory:

| Screen / route / command / window | Entry point | States to cover | Contracts to keep | Before evidence |

For "States to cover", use the
[state matrix](../user-experience-design/references/screen-states.md): the amount of data (first use, no results, all done, one, a few, many, overflow),
long or missing content, time (first load, refresh, saving, offline, stale),
failure, access, and completion. Mark each row verified with evidence, not
applicable (why), or pending.

Include internal and rarely seen views: error and not-found pages, empty states,
loading and offline states, dialogs, sheets, toasts, onboarding, settings,
permission prompts, print/export views, help screens, and minimized or
background modes (for example a mini player).

Before altering foundations, assign each inventory row direct, shared, or
automated evidence using [the evidence plan](references/evidence-plan.md).
Capture a **before** baseline on the real app for representative layouts,
critical journeys, and any distinct layout or interaction the redesign may
break. Reuse existing captures or checks only if their scope and revision
match. Record anything you could not establish before the change.

List every contract the redesign must preserve:

- element IDs, test IDs, roles, and accessible names used by tests or scripts;
- required copy and strings checked by validators or tests;
- URLs, deep links, routes, commands, flags, keyboard bindings, exit codes;
- persisted keys and formats (local storage, preferences, files, databases);
- analytics events and SEO/social metadata;
- third-party embed and licensing rules.

Run the existing test suite and record the baseline, including tests that
already fail and why.

## 4. Plan in slices, foundations first

1. **Tokens and global styles:** colors, typography, spacing, shape, motion,
   focus, and reduced-motion handling, wired through the platform's styling
   mechanism.
2. **Shared components:** buttons, inputs, navigation, cards/rows, dialogs,
   toasts, badges, media controls, empty and error states. Extract duplicated
   markup into components when it reduces drift; keep their public props/IDs.
3. **Screens, highest value first:** the first screen a new user sees, then the
   core job, then secondary and internal screens.
4. **System polish:** first paint, loading and transitions, social image and
   icons, error pages.

Each slice must leave the app working and testable. Do not mix unrelated
refactors or feature work into the redesign.

## 5. Implement against the definition

- Use tokens only; no raw colors, sizes, or durations in components.
- Show real content: real titles, artwork, and data from the product's sources.
  Never fill layouts with invented items, numbers, people, or reviews; design an
  honest empty state instead.
- Handle every applicable inventory state, including disabled, read-only,
  loading, error, zero, one, and many items, and long or missing content.
  Verify shared states once where equivalent; exercise route-specific
  variations where they actually render.
- Keep the accent for actions and current state; let content carry color.
- Accessibility as you go: semantic roles, accessible names on icon-only
  controls, visible focus, keyboard and screen-reader operation, target sizes,
  contrast measured for every new pair, reduced motion.
- Acknowledge input promptly. Use progress when the wait is perceptible,
  and keep useful content and focus in place during refresh.
- Engagement features follow the design document's ethical limits.
- Apply the platform-specific rules in
  [platform implementation](references/platform-implementation.md), especially
  styled first paint on the web and color-depth fallbacks in terminals.

When a test breaks, decide whether the contract changed (update the test only if
the change was authorized and is documented) or the redesign broke behavior
(fix the code). Never weaken a test to make the redesign pass.

## 6. Verify on the real application

- Build and run the full quality gate the repository defines.
- Verify every inventory row using the assigned evidence, compare against the
  baseline where applicable, and open every critical journey at its relevant
  sizes. Inspect the direct captures yourself and review automated failures and
  intentional visual diffs before updating baselines. Escalate to direct
  evidence when an automated result or shared fixture does not cover the risk.
- Use [visual comparison](../design-system-definition/references/visual-comparison.md)
  to distinguish craft critique, task walkthroughs, accessibility, and visual
  regression. Review first-viewport captures at the intended scale.
- Review each screen against the design document's directives and checklist,
  the usability heuristics, and the hierarchy and craft gates in
  [psychology and heuristics](../design-system-definition/references/psychology-and-heuristics.md).
  On a wide canvas, also apply the reading measure in that file.
  A capture that fails a gate, or that measure when the canvas is wide, is not
  done, even when the design document already names those principles. Fix and
  recapture. If that file is not installed, read it from the agent-skills
  collection before approving the screen. Typical findings: a failed hierarchy
  or craft gate, a board squeezed into a prose column, text over translucent
  bars, clipped titles, overlays covering controls, duplicated glyphs, hidden
  focus rings, layout shift on load, and unstyled first paint.
- Drive the main user journeys end to end. If the repository has no repeatable
  verification path, create or update one with `create-verification-skill` (or
  an equivalent project-local procedure) and run it; record the result.
- Confirm persisted user data from before the redesign still loads.

## 7. Record and hand off

- Update the design document with any decision made during implementation, and
  the decision log for non-trivial changes. Keep the agent instructions pointing
  at the design document.
- Report per screen: changed, verified (with evidence location), and anything
  skipped or unverified (third-party embeds, devices not available, production
  behavior). Name known limitations and follow-ups.
- Deliver through the repository's delivery workflow; committing, pushing,
  merging, and deploying each need the authorization the repository requires.

## Guardrails

- Preserve features, data, and contracts; a visual overhaul is not permission to
  remove capabilities or change persistence formats.
- Never copy another product's identity, artwork, or layout signature.
- Internal showcase or prototype pages must be excluded from production or gated
  by environment, not indexed, clearly labeled, and must not write user data.
- Do not install new dependencies, fonts, or services without approval; prefer
  what the stack already provides.
