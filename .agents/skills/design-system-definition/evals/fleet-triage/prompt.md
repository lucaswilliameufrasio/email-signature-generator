---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Write, Bash]
---

I'm redoing an internal build-worker app. At setup there are no machines.
Once installed, I check whether anything needs me before handoff. The current
overview leads with a setup-success message, eight counters, and a line chart.
Example incident: two jobs are delayed, one waiting 18 minutes; a compatible
worker last checked in 22 minutes ago. Sometimes telemetry itself is stale.
The overview links into a detail where a paused run can optionally be resumed.
What should the overview and run detail show? Give a design recommendation
and how you'd review it beyond seeing that the screenshot test passes. This is
a proposal, not permission to change the product.
