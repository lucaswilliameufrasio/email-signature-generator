# Compare visual directions and verify the chosen one

## Decide how much to explore

- **Composition is new, rejected, or unresolved:** compare at least two
  meaningfully different candidates on one representative screen before
  committing to a system or rolling it out. Make the alternatives about a
  real trade-off: condensed board versus grouped backlog; exception-led
  monitor versus filter-led inventory; step-first detail versus action-first
  detail. Layout, scan order, grouping, density or the position of the task
  should differ. A palette swap does not test composition.
- **A direction is approved and the change is localized:** use that pattern
  and compare before/after. Explore again if new data, a device constraint, or
  a failed task exposes a consequential choice the system does not settle.
- **Fidelity follows the question:** sketches are useful for quick elimination;
  render the serious candidates before judging hierarchy and craft. Use a
  working prototype or app to verify reflow, keyboard paths, and interaction.
  If the brief limits you to a plan or you cannot render, report the direction
  as proposed; text and wireframes are not rendered evidence.

## Make a fair comparison

1. Write the main user task and expected answer or outcome before designing.
   Name what should be noticed first and when that should change.
2. Hold content, data, task, available actions, scope, viewport, and fidelity
   constant. Use real data that can safely appear in the output, or explicitly
   labeled, representative fixtures. Use the same long names, empty and
   crowded states, and meaningful exception in each candidate. If the task
   depends on a paginated or filtered summary, test a case where another page
   or scope would change the answer. For a composition test, hold visual styling
   constant where possible; when several variables change, compare the whole
   design without crediting one variable alone.
3. Capture comparable viewports, not just full-page exports that hide the first
   read at actual scale. For each candidate, mark what leads the scan, what
   competes, how far the user goes for the deciding fact and valid action, and
   what breaks with narrow or dense content. Call out any header or summary
   that repeats the work beneath it and pushes that work out of view. If
   references are involved, compare the traits relevant to the screen's task,
   not pixel similarity.
4. Choose with a short rationale: **task → observation → decision → trade-off**.
   Show the captures and state which options lose and why. Fix the most important
   visible issue, recapture, and record why any remaining differences are
   intentional.

If the remaining decision is visual character, keep the usable composition
and compare distinct visual treatments of it. Use the same task and content.
Name what each treatment gets from the product (for example, how a print
program uses its actual artwork or how a stage header keeps work visible).
Inspect the rendered results with neutral labels when practical. Avoid a
visual device that only repeats a fact already easy to scan. If both
treatments meet the task, report the craft trade-off as judgment rather than
assigning a usability win.

## Review with a task

Give a goal without giving away where to click. For example: “You have time to
handle one blocked run before handoff. Find which is waiting longest, say what
it is waiting for, and show where you would act.” Record the expected answer,
scope, and valid end state. Keep four kinds of evidence distinct:

| Check | Useful evidence |
| --- | --- |
| Visual critique | Inspect the captures yourself: scan order, grouping, alignment, type, use of space, emphasis, domain-specific character, and fit with the brief. Cite visible elements and state, not adjectives alone. |
| Task and interaction | Drive real entry points, keyboard and touch where relevant, responsive behavior, and disabled or failure states. When testing with likely users, note unaided/assisted success, wrong answers (including false success), and abandonment; state sample and device. An agent walkthrough is evidence of the walkthrough, not evidence of user performance. |
| Accessibility | Check rendered contrast, semantics, focus order and visibility, non-color cues, target sizes, zoom/reflow, text scaling, and reduced motion where applicable. Automated checks are a supplement; do not infer conformance from a screenshot or one automated run. |
| Regression | Use stable viewport, browser, fonts and fixtures for pixel comparisons with an accepted baseline. Inspect changed pixels before updating it. A matching screenshot proves stability under that capture, not design quality. |

For a high-stakes or uncertain design, use representative participants when
available. Keep prompts neutral; vary presentation order for comparisons and
use equivalent tasks to limit learning. Ask about appeal independently of
whether people succeeded. Report a small test as formative, and say when
review was limited to an agent, expert inspection, or prototypes.

## Source notes

- [Design Council: Framework for Innovation](https://www.designcouncil.org.uk/resources/framework-for-innovation/)
  and [GOV.UK: Making prototypes](https://www.gov.uk/service-manual/design/making-prototypes)
  — explore alternatives and match fidelity to the question.
- [Dow et al.: Parallel prototyping](https://hci.stanford.edu/publications/2009/EffectOfParallelPrototyping.pdf)
  — a bounded experiment on web ads supports exploring alternatives;
  it does not prescribe a universal number of concepts or predict agent quality.
- [GOV.UK: Moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)
  and [usability benchmarking](https://www.gov.uk/service-manual/measuring-success/usability-benchmarking-a-website-or-whole-service)
  — realistic neutral tasks and separate measures for completion and false success.
- [Playwright: Visual comparisons](https://playwright.dev/docs/test-snapshots)
  — screenshot comparisons depend on capture environment.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and
  [W3C: Involving users in evaluation](https://www.w3.org/WAI/test-evaluate/involving-users/)
  — named accessibility criteria and user evaluation answer different questions.
