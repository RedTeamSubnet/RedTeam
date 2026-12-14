---
hide:
  - navigation
  - toc
---

<div class="rt-hero" markdown>

# RedTeam Subnet

<p class="rt-lead">The RedTeam subnet by Innerworks is a decentralized platform designed to drive innovation in cybersecurity through competitive programming challenges.</p>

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
<li markdown>**Submit.** Miners submit encrypted code solutions to validators.</li>
<li markdown>**Reveal and run.** Validators decrypt the submissions after a 24-hour period and run them in isolated sandbox environments.</li>
<li markdown>**Score.** Points are awarded on the quality of each solution compared to the previous best, and decay linearly over a 14-day period.</li>
</ol>

## Overview

The subnet incentivizes miners to develop and submit code solutions to various technical challenges, with a focus on enhancing security. These solutions can be integrated into real-world products to improve their security features.

## Subnet Functionality

The subnet operates with a flexible, modular structure where new programming challenges can be added or removed based on demand. Miners submit encrypted code solutions to validators, who decrypt and evaluate the submissions after a 24-hour period. This ensures the integrity of the submissions, as the original submission time is preserved, and the solutions cannot be plagiarized. Validators run the submitted code in isolated sandbox environments to ensure accurate and replicable scoring.

Points are awarded based on the quality of each solution, compared to the previous best. The system calculates emissions based on the number of points a miner has, with points decaying linearly over a 14-day period. This incentivizes continuous improvement and active participation in solving challenges.

## Example Challenge

For instance, a programming challenge may involve mimicking human language to bypass ai generated content detection algorithms. Miners develop Python scripts to trick the algorithm into thinking the generated content is human-written. The validators evaluate the submissions based on the accuracy of the generated content and award points accordingly. The best solution is selected as the benchmark for future submissions.

</div>
