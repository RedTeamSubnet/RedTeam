---
hide:
  - navigation
  - toc
---

<div class="rt-hero" markdown>

# RedTeam Subnet

<p class="rt-lead">The RedTeam subnet by Innerworks runs competitive cybersecurity programming challenges. Miners submit code solutions; validators run them in isolated sandboxes and score each one against the current best.</p>

[Start mining](./miner/README.md){ .md-button .md-button--primary }
[Run a validator →](./validator/README.md){ .rt-textlink }

</div>

<div class="rt-paths" markdown>

<div class="rt-path rt-path--primary" markdown>

<p class="rt-eyebrow">Miner</p>

### [Develop and submit solutions](./miner/README.md)

Build a solution for an active challenge, publish it as a Docker image and submit the commit for scoring.

<ol class="rt-workflow" markdown>
<li markdown>[Preparation](./miner/workflow/1.preparation.md)</li>
<li markdown>[Develop Solution](./miner/workflow/2.develop-solution.md)</li>
<li markdown>[Build and Publish](./miner/workflow/3.build-and-publish.md)</li>
<li markdown>[Submit Commit](./miner/workflow/4.submit-commit.md)</li>
<li markdown>[Monitor and Reward](./miner/workflow/5.monitor-and-reward.md)</li>
</ol>

</div>

<div class="rt-path" markdown>

<p class="rt-eyebrow">Validator</p>

### [Evaluate and score miners](./validator/README.md)

Run a validator node with Docker Compose (recommended) or PM2.

</div>

<div class="rt-path" markdown>

<p class="rt-eyebrow">Challenges</p>

### [Browse challenges](./challenges/README.md)

Specifications and testing manuals for active and past challenges.

</div>

</div>

<div class="rt-prose" markdown>

## How the subnet works

<ol class="rt-steps" markdown>
<li markdown>**Submit.** Miners submit encrypted code solutions to validators. The original submission time is preserved, so a solution cannot be copied and resubmitted as someone else's.</li>
<li markdown>**Reveal and run.** Validators decrypt the submissions after a 24-hour period and run them in isolated sandbox environments, so scoring is accurate and repeatable.</li>
<li markdown>**Score.** Points are awarded on the quality of each solution compared to the previous best. Emissions follow a miner's points, which decay linearly over a 14-day period.</li>
</ol>

Challenges are modular: new ones are added and old ones retired as demand changes. Solutions that score well can be integrated into real-world security products.

## Example: Bot Virus

In the active [Bot Virus](./challenges/bot_virus/README.md) challenge, miners submit a containerized browser bot (`bot.py` and a `Dockerfile`) that has to complete a web page without being flagged by its bot checks. The platform runs the image and returns a score between 0.0 and 1.0 with feedback.

</div>
