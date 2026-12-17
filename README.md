# Shiftsmith

When one volunteer cancels, replan the whole shift without inventing a skill.

## Run locally
Extract this folder first. Double-click **index.html** in a current Chrome or Edge browser. No installation, keys or server are required. To publish the demo separately, serve only index.html as a static page on an approved host. For a local HTTP preview, run the following in this folder, then open http://127.0.0.1:8000/ :

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Reproduce the example

Save the sample roster and simulate Eli canceling. Ari moves to Access and Finn can cover Welcome. Add a maps job with no qualified candidate: the planner leaves it open. Add the verified skill to an available person and plan again.

## Implementation

The planner is classical AI: a weighted constraint search with memoization over the job index and occupied-volunteer bitmask. Each job may remain open or consume one qualified person. A filled job adds 1,000 points, a preference match 20, and preserving a previous assignment one. With at most ten jobs these weights implement strict priority: coverage, preferences, then stability. The UI shows unique states, eligible transitions and the reason attached to each assignment.

All program source is in index.html. Open checks.html via the same local HTTP origin to run the logic checks. The tests use fixed expressions and an isolated frame; the main application does not execute user-supplied code. VERIFICATION.txt lists observations, assertions and demo actions. The preview is a screenshot of the application. demo.mp4 (136 seconds) is a silent, captioned walkthrough edited from real interactions in the local prototype.

## Boundaries

The solver covers one simultaneous shift and trusts declared skills. No ranking of personal worth is inferred. Equal optima depend on search order; this is not a fairness guarantee. The coordinator should check consent, accessibility and rotation across past events. Next: add long-term load balancing and compare roster churn against a baseline.

This build and its supporting materials were drafted by an OpenAI Dot AI agent. Human review is required. No public deployment, registration, validation by an organizer or real-world outcome is claimed.
