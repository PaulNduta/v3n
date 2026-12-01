---
title: "Wazuh Deployment Challenges"
excerpt: "A technical investigation into resource constraints encountered while attempting a local Wazuh deployment."
permalink: /projects/wazuh-deployment-challenges/
tags:
  - wazuh
  - troubleshooting
  - security-monitoring
---

## Overview

This entry records an important part of my academic lab work: attempting to deploy **Wazuh** in a virtual environment to support security monitoring and forensic investigation around web application attacks.

The deployment repeatedly failed in the available environment. Limited memory and storage were significant constraints, and repeated installation attempts did not produce a stable working server.

## What happened

The web application side of the lab — DVWA and XAMPP — was set up successfully. The difficulty arose when moving to the Wazuh server deployment. The available machine resources were insufficient for a reliable local setup, so continuing to repeat the same installation process was not a productive path.

## Decision and alternative

Rather than present an unsuccessful installation as a working implementation, I treated the problem as a design constraint and began exploring **Elastic Security** as an alternative. This led to a broader consideration of what could realistically be run locally and what might require a hosted or lighter-weight approach.

## What I learned

- Validate hardware requirements before committing to a multi-component virtual deployment.
- Treat RAM and storage as architectural constraints, not just installation inconveniences.
- Keep the working parts of a lab separate from the components that failed.
- Document unsuccessful attempts and the decisions they inform.

## Current status

Wazuh was not successfully deployed in this environment. Elastic Security was explored as an alternative; this portfolio does not claim a completed Elastic deployment or validated monitoring pipeline.

## Next steps

A stronger follow-up would compare deployment requirements, document the actual resource budget and record the outcome of any alternative setup with screenshots and test evidence.
