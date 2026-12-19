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

## 1. Know the agent list

The agent list is fixed for v1. Take the names from the [v1 table](v1.md#files) and name each
file `<agent_name>.js`. Every file must define `window.detect_<agent_name>`.

## 2. Put your files in place

Place the files in the `detections/` folder of the miner commit example. The example's `/solve`
endpoint reads every top-level `*.js` file in that folder:

```text
examples/miner_commit/detections/claude-code.js
examples/miner_commit/detections/codex.js
...
examples/miner_commit/detections/browserbase.js
```

Checklist:

- [ ] Exactly 13 files, one per configured agent. No extra files, no subfolders.
- [ ] Every name matches `^[a-z0-9-]+\.js$`.
- [ ] No file exceeds 500 lines or 64 KiB.
- [ ] No file contains `</script` or `<!--`.
- [ ] Every file defines `window.detect_<agent_name>` with `-` replaced by `_`.

## 3. Check the syntax

```sh
for f in detections/*.js; do node --check "$f" || echo "FAIL: $f"; done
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
`detections/` as it is, so it does not replace the platform's validation. Use the next steps to
check the rules the platform enforces.

## 5. Check the detector contract in a browser

This check loads each detector in a page and confirms that it is defined and returns a boolean.
It does not reproduce the platform's agent sessions.

1. Create a page that loads the detector file and calls the detector:

   ```html
   <!doctype html>
   <script src="claude-code.js"></script>
   <script>
     const fn = window["detect_claude_code"];
     console.log("defined:", typeof fn === "function");
     console.log("result:", fn());
   </script>
   ```

2. Open the page in a normal browser window and check the console. `defined` must be `true` and
   `result` must be a boolean or a `Promise`. Only a strict `true` counts as a detection.
3. If the detector is async, confirm that it resolves to a boolean within 3 seconds.
4. Open the page in a headless browser as well, and confirm your detector's result is what you
   expect in each mode. Detectors must not make network requests or depend on other files.

## 6. Check that humans are not flagged

Run every detector in a normal browser window, with no automation attached. Every detector must
return `false`. A detector that fires on a human browser fails that human session, and the whole
run scores `0.0`.

## Common issues

| Symptom | Cause and fix |
| --- | --- |
| `422` from `/score` mentioning missing or unknown files | The file set differs from the configured agent list. Rename or add files. |
| `422` mentioning line count or size | A file has more than 500 lines or more than 64 KiB. Trim it. |
| `422` mentioning markup | A file contains `</script` or `<!--`. Remove the text. |
| `413` from `/score` | The request body is larger than 4 MiB. |
| `detected` always `false` in results | The global name does not match `detect_<agent_name>` (check `-` becomes `_`). |
| Detector fires for some agents but not others | The return value is not a strict `true` (for example `"true"` or `1`). Return a real boolean. |
| Async detector always `false` | The promise did not resolve to `true` within 3 seconds. Shorten the wait. |
| `401` from `/score` | `X-API-Key` missing or wrong. Use the key provided to you. |
