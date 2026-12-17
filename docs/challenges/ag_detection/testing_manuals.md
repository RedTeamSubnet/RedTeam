# Testing Manual

This manual covers how to check your [Agent Detection v1](v1.md) submission locally before you
submit it.

The full evaluation runs on the platform and is not available to miners, so you cannot reproduce
the production score locally. Use the checks below to confirm that your files are well formed and
that your detectors behave as intended.

Reference project:
[`ag_detection_challenge`](https://github.com/RedTeamSubnet/ag_detection_challenge), with the
[miner commit example](https://github.com/RedTeamSubnet/ag_detection_challenge/tree/main/examples/miner_commit).

## Prerequisites

- Node.js 18+ (for syntax checks)
- Python 3.10+ and pip 23+ (for the miner commit example)
- A web browser (for the browser check)
- `curl` and `jq` (optional, for API checks)

## 1. Get the task

If you run the challenge API locally, check the current task. Otherwise, skip this step.

```sh
curl -s http://localhost:10001/task | jq
```

Use the agent list in the [v1 table](v1.md#submission-contract) and name each file
`<agent_name>.js`.

## 2. Put your files in place

Create `src/commit/` in the miner commit example if it does not exist, then place the files there:

```text
src/commit/claude-code.js
src/commit/codex.js
...
src/commit/browserbase.js
```

Checklist:

- [ ] Exactly 13 files, one per configured agent. No extra files, no subdirectories.
- [ ] Every name matches `^[a-z0-9-]+\.js$`.
- [ ] No file exceeds 500 lines.
- [ ] Every file defines `window.detect_<agent_name>` with `-` replaced by `_`.

## 3. Check the syntax

```sh
for f in src/commit/*.js; do node --check "$f" || echo "FAIL: $f"; done
```

Fix every reported error. `node --check` only confirms that the file parses. It does not run it.

## 4. Check the file set with the example service

Start the example service (see the [miner commit example](https://github.com/RedTeamSubnet/ag_detection_challenge/tree/main/examples/miner_commit)):

```sh
cd examples/miner_commit
pip install -r requirements.txt
cd src
uvicorn app:app --host 0.0.0.0 --port 10002
```

Then request your submission:

```sh
curl -s -X POST http://localhost:10002/solve \
  -H "Content-Type: application/json" -d '{}' | jq '.commit_files[].file_name'
```

The output must list exactly the 13 agent files. The example service returns every file in
`src/commit/` as it is, so it does not replace the platform's validation. Use the next step to
check the rules the platform enforces.

## 5. Check the detector contract in a browser

This check loads each detector in a page and confirms that it is defined and returns a boolean.
It does not reproduce the platform's agent sessions.

1. Create a page that loads the detector file, sets the agent name list, and calls each detector:

   ```html
   <!doctype html>
   <script src="claude-code.js"></script>
   <script>
     window.AGD_AGENT_NAMES = ["claude-code"];
     const fn = window["detect_claude_code"];
     console.log("defined:", typeof fn === "function");
     console.log("result:", fn());
   </script>
   ```

2. Open the page in a normal browser window and check the console. `defined` must be `true` and
   `result` must be a boolean or a `Promise`.
3. Open the page in a headless browser as well, and confirm your detector's result is what you
   expect in each mode. Detectors must not call the network or depend on other files.

## 6. Check that humans are not flagged

Run every detector in a normal browser window, with no automation attached. Every detector must
return `false`. A detector that fires on a human browser makes both human sessions fail, which
scores the whole run `0.0`.

## Common issues

| Symptom | Cause and fix |
| --- | --- |
| `422` from `/score` mentioning missing or unknown files | The file set differs from the configured agent list. Rename or add files. |
| `422` mentioning line count | A file has more than 500 lines. Trim it. |
| `detected` always `false` in results | The global name does not match `detect_<agent_name>` (check `-` becomes `_`). |
| `401` from `/score` | `X-API-Key` missing or wrong. Use the key provided to you. |
