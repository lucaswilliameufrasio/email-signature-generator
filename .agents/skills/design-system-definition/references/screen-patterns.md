# Choose a screen pattern by the job

Start with a sentence: **When [state], [person] needs to [find, compare, decide,
or act] using [facts].** Identify what should lead the scan, what can recede,
and where the person goes next. Base this on the frequency and cost of the
decision, the shape and volume of real data, and the device. A tall heading, a
dashboard, or a card grid is a choice with a cost in space and attention.

## Choose the composition

| Approach | Use when | Prefer another approach when |
| --- | --- | --- |
| List or search results | People find and open individual records; title and brief context carry the scan. Keep filters close to results and preserve their scope on return. | Comparing repeated fields or operating in bulk dominates: use a table. |
| Table | People compare records on shared fields, sort, inspect exact values, or act in bulk. Align repeated columns and numbers consistently; keep the identifying field visible. | Layout, previews, or unlike content matter more than aligned values: use a list or cards. A simple list is cheaper to scan than a table with one useful column. |
| Board | Position by stage or group is itself useful: see where work sits, spot buildup, or move it. Make column membership and counts clear; let the item title lead the card. Reserve stronger cues for actionable exceptions. | Stage is incidental or sorting and exact comparison dominate. On a narrow screen, try a grouped list preserving filters, stage and actions when showing columns together no longer helps. Provide a keyboard and click/tap alternative to dragging. |
| Card grid | Each item is a self-contained choice benefiting from a preview, variable content, or its own action: catalogs, galleries, work items within a stage. | Readers keep hunting for the same field in different cards, or boxes give unrelated facts equal weight. Use aligned rows, or sections with spacing and dividers. |
| Overview or monitor | People watch several related signals or decide where to investigate. Put a real, actionable exception where they will see it, with enough context to identify the cause or affected records. Keep routine status available and distinguish first setup, healthy, partial, stale, and unavailable data. Link directly to the affected scope. | The user has one job or needs an exact record; go to that work surface. Skip equal KPI tiles without decisions, permanent setup banners after setup, and alerts for healthy activity. An overview may have no primary button when there is nothing to act on. |
| Detail or workbench | People decide or act on one object: show its name and current state, then the relevant cause, evidence, or step and what is possible now. Put history and supporting metadata beside the task when they help, or later in the reading order. | People repeatedly switch between items and need to keep their place: try list–detail on wide displays. If the detail needs the full width or is reached by link, give it an independent route; use a single-pane flow where space is tight. Do not bury the object behind a generic page label. |
| Form or settings | One short task fits a single reading column; use groups for related fields and put explanations beside the controls they explain. Split dependent or lengthy input into steps when it improves comprehension or recovery. Group infrequent settings by user-facing topic. | Each field needs surrounding context: keep that context visible. Avoid wizards for short, independent inputs; keep routine controls outside hidden advanced sections. For a small reversible edit, try inline or a short dialog. |
| Editorial, discovery, or marketing | The job is to read, discover, evaluate, or recognize a brand. Let relevant imagery, typography, or a demonstration carry the story. A hero earns its space when it communicates the thing itself, its value, or a meaningful next action. | A returning user needs to get to work quickly, proof is missing, or a large visual pushes the task away. Narrow reading measure applies to prose, not to every image or composition; avoid invented evidence or filler copy. |

Choose charts by the question. Use a current number with units and scope for an
exact reading, a line for change over an ordered time axis, bars for comparing
categories, scatter for a relationship between numeric variables, and a table
if the task is exact lookup or detailed comparison. Show the relevant range,
units, baseline and time window; distinguish missing data from zero and do not
silently bridge gaps. Offer an accessible summary and equivalent data when
needed. Omit charts that add no insight, even if there is room for them.

On the web, start with semantic lists and tables, with native links and buttons
for row actions. Use an interactive grid only when cell navigation or editing
is part of the job and its full keyboard and focus model is supported.
For frequent actions, offer a predictable, visible path; use shortcuts as an
additional path rather than the only way to act.

## Place navigation, filters, and secondary actions

- Use a compact top-level navigation when destinations are few and fit.
  Use a side rail when users switch frequently across several named work
  areas or need persistent hierarchy. Avoid spending a wide rail on one or
  two infrequent links. On narrow screens, keep the current location and
  frequent destinations visible or reachable through platform navigation.
- Use tab semantics for peer panels switched in place, such as Board and
  List. Use links for routed destinations and a disclosure for optional
  supporting content; these have different keyboard and history behaviors.
  A second navigation level should answer a different question than the first.
- Show frequently used filters next to the affected results. Tuck rare
  filters behind a clear control when space is limited, but keep active
  constraints visible and clearable. Preserve the current scope and useful
  sort when opening or returning from detail.
- Keep the frequent or urgent action visible and near its subject. An
  overflow menu suits infrequent actions when there is a recognizable trigger.
  Keep accessible names scoped to the item and explain temporarily unavailable
  actions when the operator could remedy the cause.

## Set hierarchy and density

- **Model the first read per state.** Example: an unconfigured fleet may lead
  with setup; a configured fleet with a stalled queue leads with the wait,
  the known cause or clearly labeled evidence to investigate, and a route to
  the affected work. A workflow detail can lead with the run name and waiting
  step. Reserve destructive or recovery actions for contexts where they are
  applicable; show why an action is unavailable when knowing that helps.
  When stale telemetry prevents a current decision, say what is unknown.
  Label retained observations and their age without implying current status.
- **Use the scale of the content.** A board can have peer column headings and
  task titles. A detail can use ordinary-sized type with strong placement and
  alignment. A large number earns the space when that number is the decision.
  Keep routine statuses quiet, and use readable words plus a second visual cue
  for meaningful states. Preserve enough contrast in supporting information to
  read it without strain.
- **Compress repeated chrome and low-value metadata first.** Align identifying
  fields, dates, units, and numbers across repeated items; tabular numerals
  help when values should line up. Use compact layouts for repeat comparison and
  more room for touch, editing, or extended reading. Preserve focus, hit areas,
  access to full names, and scanning at realistic volumes. Avoid hover-only
  access to essential content.
- **Adapt composition to the platform.** Prioritize touch and a manageable
  reading order on narrow screens; use wide space, keyboard focus, and familiar
  shortcuts on desktop where they help. Let data surfaces use width while
  keeping prose and forms readable. If board labels or visit facts no longer
  fit together, wrap at word boundaries or change the grid; don't split a
  stage name mid-word to keep more columns. On a terminal, use alignment,
  weight, and labels that survive no-color mode. Keep intentional horizontal
  scrolling inside the data region rather than moving the whole page with it.
- **Keep summaries proportional to the work.** A lead summary earns space
  when it explains scope, freshness, or a cross-record exception. If it repeats
  names, values, or actions in a short list directly below, put that context
  in the list header or a compact strip. Use a jump link for a real distance
  or accessibility need; it is not a substitute for seeing the start of the
  work at ordinary scale. Check a narrow viewport's height as well as its width.
- **Name the scope beside the summary.** For paginated or filtered work, say
  which groups and items the counts, rankings, or exceptions cover. A group total
  can include items not yet on screen, while “most items” may compare only the
  groups on this page. If the full scope matters and the data is partial, put
  the way to see more next to the summary.
- **Give the product a recognizable detail that helps.** A waiting step
  connected to its recovery action, a clear stage rhythm, or an editorial image
  crop can do more than a decorative gradient. Use motion to explain a change
  or serve the expressive brief; avoid motion that repeatedly interrupts a
  scan. Keep the same semantics when motion is reduced.

## Choose the visual treatment without changing the job

| Treatment | Earns its place when | Reconsider when |
| --- | --- | --- |
| Oversized type, expressive face, or hero | A title, image, or a real deciding number deserves sustained attention, or the brief asks for a memorable opening. | Returning users need comparisons or controls immediately, repeated items are peers, or one large metric is an arbitrary winner. |
| Quiet rules, tinted groups, borders, and elevation | Spacing and rules align repeated rows; a tint makes stages or scopes readable; a defined edge or elevation communicates selection, interactivity, layering, or a distinct item. | Every section looks like a separate clickable card, or decoration consumes more space than the information it groups. |
| Badges, icons, and colored alerts | A short label distinguishes a state or category people act on. A familiar icon or text cue reinforces meaning. | Every field becomes a pill, normal activity looks urgent, or a badge repeats a column heading without adding a decision cue. |
| Gradient, texture, illustration, or photography | It contributes product character, depicts the subject, or encodes data with an appropriate legend. Protect text, focus and contrast on the rendered surface. | It masks the subject, invents evidence, or draws attention away from the work. Avoid style presets unless requested or supported by the project's approved direction. |
| Dark, light, or system themes | User preference, actual viewing context, or brand gives a reason. Measure states and graphics in every theme that ships; follow system preference when the product supports it. | The choice is only a mood board convention, or muted data and control states become hard to read. |
| Motion | It shows where something moved, what a control did, or makes an intentional expressive moment work. | It delays work, reorders live information while people are reading, or requires animation to understand what happened. |

## Source notes

Use these as precedents, not global layout requirements. Check the recommendation
against the actual task and platform before turning it into a project directive.

- [Atlassian: configure board columns](https://support.atlassian.com/jira-software-cloud/docs/configure-columns/)
  and [card fields](https://support.atlassian.com/jira-software-cloud/docs/customize-cards/)
  — stages, counts, and a deliberately short set of card fields.
- [IBM Carbon: contained list](https://www.carbondesignsystem.com/building-blocks/core/components/contained-list/guidelines),
  [data table](https://www.carbondesignsystem.com/building-blocks/core/components/data-table/guidelines),
  and [tile](https://www.carbondesignsystem.com/building-blocks/core/components/tile/guidelines)
  — different primitives for reading, comparison, and self-contained items.
- [AWS Step Functions: execution details](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-view-execution-details.html#exec-details-intf-error-banner)
  — an operational example that points from an execution failure to the
  failing step and its details.
- [Saket et al.: task-based visualization effectiveness](https://arxiv.org/html/1709.08546v3)
  — chart effectiveness changes with the task; the study's few small datasets
  do not rank every chart for every dataset.
- [W3C: dragging movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
  — a move menu is one possible single-pointer alternative; also test
  keyboard operation.
- [W3C APG: Grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/)
  — an interactive grid brings a focus and keyboard contract beyond a static
  table. [Tabs](https://www.w3.org/WAI/ARIA/apg/patterns/tabs/) and
  [disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) also
  carry distinct interaction contracts.
- [GOV.UK: Structuring forms](https://www.gov.uk/service-manual/design/form-structure)
  — splitting unfamiliar or branching questions is a starting point; research
  with internal, repeat users can justify grouping related fields.
- [Android: adaptive canonical layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts)
  — list–detail and a supporting pane are different jobs; adapt both to window
  size and preserve the selected item across the transition.
- [Carbon: Typography style strategies](https://www.carbondesignsystem.com/building-blocks/foundations/typography/style-strategies),
  [USWDS: Landing page](https://designsystem.digital.gov/templates/landing-page/),
  and [Apple: Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
  — precedents for task-focused versus expressive typography, meaningful
  introductory content, and motion suited to purpose.
- [Carbon: status indicators](https://www.carbondesignsystem.com/building-blocks/core/patterns/status-indicators)
  and [Apple: Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)
  — status combines meaningful cues, and appearance changes need their own
  treatment and checks.
