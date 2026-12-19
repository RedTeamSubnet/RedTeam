# Testing Manual

This manual covers how to test your [Agent Detection v1](v1.md) detectors before you submit them.

The platform does not provide a testing setup for miners, and the full evaluation runs privately, so
you cannot reproduce the production score locally. Instead, host your own detection page and run
each agent against it one by one. This confirms that your detectors fire for their own agent, stay
quiet for the others, and do not flag humans.

Reference: [`ag_detection_challenge`](https://github.com/RedTeamSubnet/ag_detection_challenge).

## Prerequisites

- Node.js 18+ (for syntax checks)
- A web server you control, reachable from the browsers and agents you test with (any static host
  works, for example `python3 -m http.server` or a tunnel to your machine)
- The agents listed in the [v1 table](v1.md#files), each available to run in a browser session

## 1. Know the agent list

The agent list is fixed for v1. Take the names from the [v1 table](v1.md#files) and name each
file `<agent_name>.js`. Every file must define `window.detect_<agent_name>`, with `-` replaced by `_`.

## 2. Write the files

Keep one file per agent in a single folder, for example `detections/`:

```text
detections/claude-code.js
detections/codex.js
...
detections/browserbase.js
```

Checklist:

- [ ] Exactly 13 files, one per configured agent. No extra files, no subfolders.
- [ ] Every name matches `^[a-z0-9-]+\.js$`.
- [ ] No file exceeds 500 lines or 64 KiB.
- [ ] No file contains `</script` or `<!--`.
- [ ] Every file defines `window.detect_<agent_name>` (with `-` replaced by `_`) and returns a strict boolean.
- [ ] No file makes network requests or depends on other files.

## 3. Check the syntax

```sh
for f in detections/*.js; do node --check "$f" || echo "FAIL: $f"; done
```

Fix every reported error. `node --check` only confirms that the file parses. It does not run it.

## 4. Host a test page

Create a page that loads one detector file and reports what it returns. Serve the page and the
detector files from your own server, so you can point any agent at the page's URL.

```html
<!doctype html>
<script src="/detections/claude-code.js"></script>
<script>
  const fn = window["detect_claude_code"];
  const result = typeof fn === "function" ? fn() : "missing";
  Promise.resolve(result).then((value) => {
    document.body.textContent = "defined: " + (typeof fn === "function") +
      " | result: " + value + " (" + typeof value + ")";
  });
</script>
```

Change the `src` and the global name for each agent you test. Keep the page itself simple, so the only
thing that changes between runs is the agent visiting it.

Serve the folder over HTTP. Opening the file with `file://` can block scripts or change what the
detector sees.

## 5. Run each agent one by one

For each agent in the [v1 table](v1.md#files):

1. Load only that agent's detector in the test page (or load all 13 and read only that agent's
   global).
2. Start a session with that agent and have it open your test page URL.
3. Record the page output: `defined` must be `true`, and `result` must be `true` for the matching
   agent.
4. Confirm that the other detectors return `false` in the same visit. A detector that fires for
   another agent counts as a collision and fails that agent's session.
5. Close the session before starting the next agent, so one run does not leak into the next.

Repeat with a normal browser window as a human visitor. Every detector must return `false`.

Only a strict `true` counts as a detection. Truthy values such as `1`, `"yes"`, or `{}` do not.

## 6. Check async detectors

If a detector returns a `Promise`, confirm that it resolves to a boolean within 3 seconds. A
promise that resolves later, or rejects, counts as `false`.

## 7. Check that humans are not flagged

Open the test page in a normal browser window, with no automation attached, and run all 13
detectors. Every detector must return `false`. A detector that fires on a human browser fails that
human session, and the whole run scores `0.0`.

## Common issues

| Symptom | Cause and fix |
| --- | --- |
| `defined: false` on the test page | The global name does not match `detect_<agent_name>` (check `-` becomes `_`), or the script path is wrong. |
| Detector fires for some agents but not others | The return value is not a strict `true` (for example `"true"` or `1`). Return a real boolean. |
| Detector fires for more than one agent | The signal is too broad. Narrow the check so only the target agent triggers it. |
| Async detector always `false` | The promise did not resolve to `true` within 3 seconds. Shorten the wait. |
| Page shows nothing or script errors | Check the browser console. Confirm the server returns the `.js` files and the path is correct. |
| `422` from `/score` mentioning missing or unknown files | The file set differs from the configured agent list. Rename or add files. |
| `422` from `/score` mentioning line count or size | A file has more than 500 lines or more than 64 KiB. Trim it. |
| `422` from `/score` mentioning markup | A file contains `</script` or `<!--`. Remove the text. |
| `413` from `/score` | The request body is larger than 4 MiB. |
| `401` from `/score` | `X-API-Key` missing or wrong. Use the key provided to you. |
