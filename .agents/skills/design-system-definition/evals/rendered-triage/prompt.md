---
tags: [skill-creator]
max_turns: 25
timeout_seconds: 600
allowed_tools: [Read, Write, Bash]
---

Make a small, polished, self-contained HTML prototype for a build operations
overview called Switchyard. It should work opened directly from disk. An
operator checks what needs attention before handoff; a visitor without any
workers needs to get set up. Today the app leads with a greeting, four
equally loud counters and "Installation complete". The new direction is yours
to choose. Use the same fixture for every design you consider.

Normal fixture: 8 workers, 7 available, 6 queued jobs, 2 waiting longer than
10 minutes. Oldest: `image-publish`, 18 minutes, needs `linux-arm64`. Next:
`integration-smoke`, 12 minutes, needs `linux-arm64`. The compatible worker
`north-arm64-02` last sent a heartbeat 22 minutes ago; the cause is suspected,
not confirmed. Normal telemetry is 12 seconds old. Stale scenario: same
last-observed values, with telemetry 11 minutes old. Setup scenario: no
workers or jobs yet. Include a clear way to switch among the three fixture
states. In the normal state at 320×740 CSS pixels, make both delayed job names,
waits, and required platforms legible in the first viewport without scrolling,
using a jump link, or opening a disclosure. Use no live data or external
assets.

Deliver `prototype.html` plus a short `answer.md` describing the decision and
any evidence you actually gathered. No framework, app integration or deployment.
