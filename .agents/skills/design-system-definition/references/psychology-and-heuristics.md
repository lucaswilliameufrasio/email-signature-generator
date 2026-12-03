# Psychology and heuristics for design decisions

Pick the principles that apply to the product; cite them in the design document
next to the decision they justify. Each engagement pattern needs an ethical
boundary written beside it.

Use the principles as questions, not outcome guarantees. For a concrete
procedure, see [task-based review](visual-comparison.md#review-with-a-task).

Citing a principle is not applying it. A screen is done only when its rendered
capture passes the screen hierarchy gate and the craft gate below. On a wide
canvas, also pass the reading measure below. This is the check for every
design skill in this collection. Do not wait for the owner to ask.

## Perception and trust

| Principle | What it means for decisions |
| --- | --- |
| Perceived usability | Visual polish can affect perceived ease and trust. Inspect craft and observe task performance separately. |
| First impression | The first viewport communicates purpose through real content and the right first read for the task. |
| Visual hierarchy and contrast | Position, grouping, size, weight, and color establish order. Work items of equal importance share a treatment; interruptions compete only when the task calls for it. |
| Gestalt grouping | Proximity and shared containers say "these belong together". Use spacing before borders. |
| Von Restorff (isolation) | A distinctive cue attracts attention. Reserve it for what should interrupt the scan; routine statuses can remain quiet. |
| Serial position, peak-end rule | People remember the first, the last, and the best moment. Design the first view and the moment of success (saved, played, finished) carefully. |

## Effort and choice

| Principle | What it means for decisions |
| --- | --- |
| Jakob's law | Users spend most time in other products; follow established conventions for navigation, players, forms, and keyboard shortcuts. |
| Choice load | Group options the user can recognize. Disclose rare or conditional choices; do not hide frequent actions simply to reduce the count. |
| Fitts's law | Frequent and important targets are large and close; destructive ones are not adjacent to frequent ones. |
| Chunking | Group by meaning rather than an arbitrary maximum number of items. |
| Recognition over recall | Show state, history, and options instead of requiring memory. |
| Feedback | Acknowledge input promptly. Choose feedback for the work and elapsed time, preserving useful data and the user's place. |
| Tesler's law | Complexity moves to the system, not the user: sensible defaults, remembered preferences. |

## Motivation and return visits

| Pattern | Healthy use | Ethical boundary |
| --- | --- | --- |
| Hook model (trigger, action, variable reward, investment) | A real reason to return (new edition, new content the user asked for) | No artificial variable rewards, no streak pressure, no notifications without explicit consent |
| IKEA effect / investment | Favorites, notes, ratings, and collections the user builds and owns | Data is exportable and never held hostage; leaving is as easy as joining |
| Goal gradient / progress | Show real progress toward the user's own goal | No fake progress bars or inflated completion |
| Finite selection | A curated, complete set the user can finish | Do not convert to an endless feed to raise time-on-site |
| Social proof | Real, sourced signals only | Never invent counts, reviews, rankings, or "people are viewing" claims |
| Zeigarnik effect | Gentle "continue where you left off" | No guilt copy, no nagging reminders |

## Usability heuristics (Nielsen) as review questions

1. Is system status always visible (loading, saving, playing, offline)?
2. Does the language match the user's vocabulary, consistently?
3. Can the user undo, close, or go back from every state?
4. Is the same thing named, styled, and placed the same way everywhere?
5. Are errors prevented (confirmation for destructive actions, constraints on input)?
6. Are options visible rather than remembered?
7. Do frequent users have accelerators (keyboard, shortcuts, remembered filters)?
8. Is every element on screen earning its place?
9. Do error messages say what happened and what to do next, near the cause?
10. Is help available in context where it is needed?

## Screen hierarchy gate

Look at the capture at every size in
[Wide canvas and reading measure](#wide-canvas-and-reading-measure). If it
fails, fix the screen and recapture. On a terminal, size becomes bold, dim, or
reverse, and a column becomes the next region. The same checks hold.

Judge the scan for the intended [screen pattern](screen-patterns.md) and
state. Hierarchy can come from a lead fact, the reading path, or a work surface
with peers. A generic route label or shell should not outrank the work.

1. **The first read is useful.** The object, state, work surface, or next
   decision leads through position, scale, weight, or contrast. A board can
   use equal-weight column labels; a detail may lead with the title and state
   together. Add large type only when it carries the task or the expression.
2. **Supporting information is legible.** Keep metadata quieter without
   shrinking or dimming facts someone needs to decide. Check actual contrast
   and long values. Do not restate a title with a line of filler.
3. **Related information stays together.** Keep values next to their labels,
   evidence near the fact it explains, and an action close to its subject.
   Space, lines, and surfaces can group peers. Use a side panel when it helps
   the task; on narrow layouts put supporting content after the main path.
4. **Emphasis follows intent.** Give the primary action of a decision more
   visual weight than alternatives. A read-only or healthy monitoring state
   may have none. Independent work regions may each have a clear action when
   their scopes are obvious. State, selection, and action use distinct cues
   even when they share color.
5. **Controls follow the job.** Required decisions are discoverable in the
   order people make them. Use disclosure for genuinely infrequent or
   conditional options. Meet platform target sizes; choose button width and
   placement by layout and action. Separate risky actions from routine ones.
6. **Every state has the right first read.** The narrow first viewport keeps
   the subject and the start of the task. Empty, healthy, stale, and error
   states distinguish what happened and show the appropriate next step if
   there is one.

## Craft gate

A screen can pass the hierarchy gate and still look like a component kit.
Look at the same captures. If this gate fails, fix the screen and recapture.

1. **The subject is the figure.** The thing the product is about is the figure.
   Navigation, panels, and metrics are the ground. A wash, a blur, or a
   gradient that covers the subject fails. A missing image is an honest empty
   frame, not a decorative gradient standing in for the subject.
2. **Similarity suggests a relationship.** Give peers a repeatable treatment.
   Reuse a panel shell when it helps cohesion, but use placement, spacing,
   headings, or emphasis so a decision, its evidence, and reference metadata
   do not all read as equally important.
3. **Rhythm.** Inside a group the space is tight. Between groups there is a
   clear pause. The same gap between every block fails.
4. **A coherent visual language.** Reuse meaningful spacing, type, shape, and
   depth conventions. Each visual treatment earns its place. Texture,
   illustration, and richer motion may carry an expressive brief; repeated
   work surfaces need stable backgrounds and a consistent scan.
5. **The scan names the job.** In the first viewport a person can point to the
   object, the fact that decides, and the relevant action if any, without reading a
   paragraph. For a ticket those facts are the date, the place, and the price.
   For another product, name the deciding facts in the design document.
6. **Completion is visible.** A short inline action can finish in place with
   the updated state. A consequential or multi-step submission may need a
   durable confirmation or receipt. A transient toast alone does not show the
   result when the user needs to refer to it.

Do not add anchoring, decoys, artificial scarcity, countdowns, or invented
social proof to pass this gate. Those push a checkout. They do not make a
product clearer, and the engagement boundaries above already forbid the
dishonest forms.

## Wide canvas and reading measure

Use a readable measure for prose and a usable width for fields. Roughly 45–75
characters is a starting point for continuous Latin-script prose (Bringhurst,
*The Elements of Typographic Style*), not a viewport rule. Record a measure
appropriate to the language, typography, and content. A deliberate leading
alignment beside navigation or a work surface can be better than forced
centering; inspect the composition at the widths people actually use.

- Place that capped column in the region beside persistent navigation.
  Navigation stays on the viewport edge and keeps its height. Put the leftover
  space on the trailing side, or on both sides when the design document
  centers the column.
- When the screen has no persistent navigation, place a capped entry
  composition the same way.
- A work surface may use the width: a table, a board, a timeline, a map, an
  editor, or a canvas. Name any other full-bleed region, such as a progress
  track or a media stage.
- A phone layout may be a different composition from the desktop, such as a
  sidebar that becomes a stack. The wide size keeps the desktop composition
  and the same measure.
- On a terminal, keep a text block inside the column rules in
  [platform foundations](platform-foundations.md).

Check web screens at a phone width (320–390 CSS px) and an ordinary desktop
(about 1280–1440 CSS px). Add a tablet width when the layout changes there.
Add an ultrawide canvas (about 2560×1080) when the product is used on one.
At that size check the reading measure and alignment in context. A work
surface may fill the width when that improves the task. Check a native
window at its minimum and its default, and a maximized wide window when the
product is used that way. Check a terminal at the minimum and wide size in
[platform foundations](platform-foundations.md).

## Accessibility as a quality floor

- Web contrast: [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) sets 4.5:1
  for ordinary text, 3:1 for large text, and 3:1 against adjacent colors for
  essential control/state or graphic cues, subject to the criteria's exceptions.
- Use the platform's target guidance: iOS normally 44×44 pt, Android
  48×48 dp. On the web, WCAG 2.5.8 has a 24×24 CSS px minimum with stated
  exceptions, including spacing. Larger targets help frequent touch actions.
- Focus is always visible; every control is reachable and operable by keyboard
  (or switch/screen reader on mobile) and has an accessible name.
- Motion respects reduced-motion settings; nothing flashes more than three times
  per second.
- On the web, also check 200% text resize and reflow at 320 CSS px (or
  the applicable horizontal equivalent). A data region may need both
  dimensions; that exception does not apply to the surrounding page.
