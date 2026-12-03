# Plan redesign evidence by risk

Inventory all in-scope routes, roles, layouts and applicable states before
choosing how to verify them. The inventory is a coverage map, not a request
for a screenshot of every permutation. Use this record for each screen/state
or a group that shares the same rendering and behavior:

| Route and state | Distinct risk or shared pattern | Relevant size/theme | Direct, shared, or automated evidence | Result or gap |
| --- | --- | --- | --- | --- |

| Evidence | Use it when | Record |
| --- | --- | --- |
| Direct | Critical journey; a distinct layout or breakpoint; a state that changes the first read, available action, permission, or risk; or a defect that another check cannot detect. | Visually inspected capture at applicable sizes and the actions exercised on the real app. For a redesign, keep comparable before/after when the old state is reproducible, using the same fixture, role, viewport, and theme. |
| Shared | Multiple routes render the same component, variant, tokens, shell constraints and behavior under comparable content. | Representative state and the routes it covers, plus a route-level check proving the component is wired through the actual entry point. Review separately when content, layout, action, permissions or variants differ materially. |
| Automated | Stable, repeatable assertions such as route reachability, overflow, focus, error messages, permission checks, and persisted-data compatibility. | The fixture, browser/viewport and command or result. A visual baseline must be accepted first; inspect meaningful diffs before updating it. A green smoke test cannot prove visual craft. |

Start with an ordinary desktop and a narrow viewport where supported. Add a
size or theme when composition, wrapping, input, or contrast actually changes,
including ultrawide when people use it. Test meaningful combinations, such as
a long title in the narrow layout or a permission change while a dialog is
open. Mark genuinely impossible states **not applicable** with a reason.

Missing fixtures, unavailable devices or unverified states stay **pending**
with a reason. Do not call the redesign complete while required coverage is
pending. When shared evidence breaks its assumptions, split the group and
inspect the affected screen directly. Keep a visible result per inventory
row even if several rows link to the same evidence.
