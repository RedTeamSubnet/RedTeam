---
title: Challenges
---

# Challenges

## Overview

Each challenge covers one security or automation problem and has its own specification, testing manual and submission rules. Challenges are versioned: a new version raises the difficulty or changes the contract, and older versions stop accepting submissions.

## Active challenge

- **[Bot Virus v2](bot_virus/v2.md)**: build a containerized browser bot that completes the challenge web page without being flagged by its bot checks.

## Challenge versions

- **Active version**: the version currently accepting submissions, named at the top of each challenge's README.
- **Deprecated versions**: earlier versions of a challenge, kept in the challenge's deprecated folder for reference.
- **Inactive challenges**: challenges that no longer accept submissions, listed under [Inactive challenges](#inactive-challenges) and in the navigation.

!!! warning "Important"
    - Do not develop submissions for deprecated challenge versions.
    - Submissions for inactive challenges are rejected.
    - Check the challenge README for the current active version before you start.

## Testing and validation

Each challenge provides resources for checking a submission locally before you build and submit it:

- **Testing manual**: step-by-step local testing, linked from each challenge README.
- **Validation tools**: pre-submission checks, for example Ruff for Bot Virus.
- **Example code**: templates and reference implementations in the challenge repositories.

A local pass confirms that a submission meets the requirements; it does not guarantee the production score.

## Miner checklist

1. **Pick the active challenge.**
    - Open the [active challenge](#active-challenge) README and its version-specific documentation.
2. **Develop and test your submission.**
    - Follow the provided templates.
    - Test locally with the testing manual and validation tools.
    - Check that your code meets every technical constraint.
3. **Place your files in the submission path.**
    - Use the challenge's dedicated submission path (see its README).
    - Check that every required file is present and correctly named.
4. **Build the commit.**
    - Follow [Building a Submission Commit](../miner/workflow/3.build-and-publish.md).
    - Build and tag your Docker image, then push it to your Docker Hub repository.
5. **Submit.**
    - Get the SHA256 digest of the pushed image.
    - Update your miner's `active_commit.yaml` with the image reference.
    - Submit and monitor your score.

## Inactive challenges

These challenges no longer accept submissions. Their documentation is kept for reference.

- **[BEX Tracer](bex_tracer/README.md)**: identify which Chrome extensions are active by detecting their page-visible behavior.
- **[Anti-Detect Browser Detection (ADA)](ada_detection/README.md)**: identify which commercial anti-detect browser is driving a session, without firing on human traffic.
- **[Auto Browser Sniffer (AB Sniffer)](ab_sniffer/README.md)**: detect and identify automation frameworks by analyzing behavior and technical signatures.
- **[FlowRadar](flowradar/README.md)**: train and run a two-stage model pipeline for VPN detection from network flow data.
- **[FlowPrint](flowprint/README.md)**: classify device OS from network flow data.
- **[Historical Fingerprinter](historical_fingerprinter/README.md)**: fingerprint browser metrics and link spoofed data to previously seen visitors.
- **[Device Fingerprinter](dev_fingerprinter/README.md)**: build a browser SDK that identifies the same physical device across browsers.
- **[Humanize Behaviour](humanize_behaviour/README.md)**: write bot scripts that mimic natural human interaction with web forms.
