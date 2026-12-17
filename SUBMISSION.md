# Shiftsmith

**When one volunteer cancels, replan the whole shift without inventing a skill.**

Track: Agentic AI & Autonomous Systems

## Why this problem
Moving an ASL volunteer to cover the welcome desk can leave visitors without interpretation. A coordinator needs an alternative that respects hard skill constraints and keeps as many previous assignments as possible. Shiftsmith proposes, explains and exports one roster for human approval.

## What it does
Save the sample roster and simulate Eli canceling. Ari moves to Access and Finn can cover Welcome. Add a maps job with no qualified candidate: the planner leaves it open. Add the verified skill to an available person and plan again.

## How it works
The planner is classical AI: a weighted constraint search with memoization over the job index and occupied-volunteer bitmask. Each job may remain open or consume one qualified person. A filled job adds 1,000 points, a preference match 20, and preserving a previous assignment one. With at most ten jobs these weights implement strict priority: coverage, preferences, then stability. The UI shows unique states, eligible transitions and the reason attached to each assignment.

## Challenge and result
Greedy matching can put the only dual-skilled person on an easy job and leave another uncovered. An included test demonstrates exactly that trap. The solver reserves a scarce skill when an alternative exists, without assigning a person twice.

## Limits and next test
The solver covers one simultaneous shift and trusts declared skills. No ranking of personal worth is inferred. Equal optima depend on search order; this is not a fairness guarantee. The coordinator should check consent, accessibility and rotation across past events. Next: add long-term load balancing and compare roster churn against a baseline.

## Tools and attribution
The prototype runs in a browser with plain HTML, CSS and JavaScript. Its examples are synthetic. An OpenAI Dot AI agent drafted the design, application code, examples, tests, presentation materials and entry text. Playwright and Chromium exercised the local build; the silent walkthrough uses captured app states with edited timing, captions and a pointer added using Pillow and FFmpeg. No hosted AI inference, private user data or external application libraries are required at runtime.
