# Agent Detection Challenge

The Agent Detection challenge tests whether you can write browser-side detectors that identify
which AI agent is visiting a page. You submit one JavaScript detector per configured agent. The
platform opens the challenge page in a session driven by each agent, runs your detectors, and
scores how many agent sessions you identified, while making sure real humans are not flagged.

**Active version: [v1](v1.md).**

## How it works

1. You fetch the current task from `GET /task`.
2. You write one detector file per configured agent (for example `claude-code.js`) following the
   [v1 contract](v1.md#submission-contract).
3. You verify the files locally (see the [testing manual](testing_manuals.md)).
4. You submit the files as `commit_files` to `POST /score`.
5. The platform runs the sessions, collects each detector's result, and reports the score. Read
   the latest run with `GET /result`.

The evaluation environment is private. Local checks confirm that your submission is well formed,
but a local pass does not guarantee the production score.

## Submission at a glance

| Item | Requirement |
| --- | --- |
| Files | Exactly one `<agent_name>.js` per configured agent. No extra, missing, or duplicate files. |
| Language | JavaScript that runs in the browser. |
| Entry point | A global `window.detect_<agent_name>()` function, with `-` replaced by `_`. |
| Size | At most **500** lines per file. |
| Output | `true` when the agent is detected, `false` otherwise (may also return a `Promise`). |

## Scoring at a glance

- Each agent session is `found` when its own detector fires and no other detector fires.
- Both human sessions must pass (no detector fires on them). If either fails, the score is `0.0`.
- Up to 3 agent sessions may go missing without a penalty beyond the lower denominator. More
  missing sessions than that scores `0.0`.
- Score = `found / (agent sessions - missed)`, rounded to 4 decimals.

Details are in [v1 — Scoring](v1.md#scoring).

## Resources

- [Agent Detection v1](v1.md): the full submission contract, payload, and scoring rules
- [Testing manual](testing_manuals.md): local checks before submitting
- [Challenge repository](https://github.com/RedTeamSubnet/ag_detection_challenge)
- [Miner commit example](https://github.com/RedTeamSubnet/ag_detection_challenge/tree/main/examples/miner_commit)
- [Building a submission commit](../../miner/workflow/3.build-and-publish.md)
