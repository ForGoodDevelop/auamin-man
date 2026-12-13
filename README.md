# AuAmin Man｜包准阿明

<p align="center"><img src="assets/branding/01_auamin_public_logo.png" alt="AuAmin Man public edition logo" width="176"></p>

**萬事應允，一手包辦。核准疲勞終結者。**

**Public Edition v1.5.0 — Portfolio Preview Release**

[繁體中文](README.zh-TW.md) · [Architecture](ARCHITECTURE.md) · [Test evidence](TEST_REPORT.md) · [Roadmap](KNOWN_ISSUES.md)

> **Portfolio preview (2026-12-13).** The public product is derived from an existing v1.4.0 engineering baseline. The sanitized v1.5.0 source, Windows installer and release tag are not yet published or verified. This repository presents the product, architecture, and historical engineering evidence, not a downloadable build.

## Make humans human again.

AI agents can work for hours, yet humans still spend time supervising permission requests, checking workflow state, and preserving records. AuAmin Man is a Windows-oriented, Zero-LLM workflow companion designed to address approval fatigue through scoped human-in-the-loop authorization assistance, deterministic monitoring, health diagnostics, and digital evidence archiving.

Born in Taiwan. Inspired by Austronesian roots. Built for the Agent Era.

## What it is designed to do

| Capability | Engineering scope |
| --- | --- |
| Workflow monitoring | Chrome / Edge, browser profiles, conversation and profile-wide sessions; Chat, Work, Dot and Unknown mode classification |
| Authorization management | Explicit user-defined session boundaries, risk review, state tracking, emergency stop and unique event attribution |
| Digital evidence | Approval-event metadata, conditional screenshots, payload records, lifecycle and audit history |
| Local and cloud archive | SQLite, local records, optional Google Drive synchronization and read-back verification |
| Operational resilience | Local dashboard, notifications, health monitoring, independent watchdog and diagnostic CLI |
| AI-assisted setup | Planned standalone Setup Assistant and dashboard Prompt Studio using deterministic templates |

**Zero-LLM** describes the runtime design: AuAmin Man's core uses deterministic Go logic rather than calling an external language model. AI-assisted software development and optional prompts copied into a separate AI tool are distinct from runtime inference.

<p align="center"><img src="assets/branding/02_hero_key_visual.png" alt="AuAmin Man key visual" width="880"></p>

## Four faces of AuAmin Man

This brand artwork illustrates the intended state vocabulary. It is not a set of software screenshots.

| Normal | Alert |
| :---: | :---: |
| <img src="assets/branding/03_mascot_normal.png" alt="Normal" width="146"> | <img src="assets/branding/04_mascot_alert.png" alt="Alert" width="146"> |
| Healthy operation and recovery | Attention or review needed |

| Standby | Sleep |
| :---: | :---: |
| <img src="assets/branding/05_mascot_idle.png" alt="Standby" width="146"> | <img src="assets/branding/06_mascot_sleeping.png" alt="Sleep" width="146"> |
| Ready, waiting for work | Paused or not yet active |

[Brand asset manifest](BRAND_ASSET_MANIFEST.md)

## Engineering evidence

The v1.4.0 delivery report records a full automated regression pass (186.602 s), Linux/headless Chrome validation, Windows x64 cross-compilation and PE-resource checks. Later native Windows observations identified further defects. These historical results are not v1.5.0 test results.

See [test report](TEST_REPORT.md), [known issues](KNOWN_ISSUES.md) and [release checklist](PUBLIC_RELEASE_CHECKLIST.md).

## Quick start

The public installable package is not available yet. Do not use a private-edition installer as the public release. See the [planned onboarding guide](GETTING_STARTED.md), [Google Drive guide](GOOGLE_DRIVE_OAUTH_GUIDE.md) and [Prompt Studio guide](PROMPT_STUDIO_GUIDE.md).

## System design

The Go-based design separates a local dashboard and workflow engine, browser adapters, authorization/session state, evidence and persistence, cloud synchronization, health watchdog, and CLI. The public edition targets isolated installation and configuration, generic defaults, static branding and replacement of the original dynamic mascot subsystem.

[Architecture and engineering design →](ARCHITECTURE.md)

## A name that travels across oceans

Au comes from the reconstructed Austronesian root *au₂* (“yes”), and Amin from *amin* (“all; finished”). The comparative dictionary records cognates in Taiwan, including Atayal and Papora for the former, and Bunun, Paiwan and Amis for the latter. Au evokes English “all”; Amin sounds like 阿明, a familiar Taiwanese nickname. Man nods to “Yes Man” and the friendly superhero. 包准 plays on both handling approvals and 包準, the promise of getting things done. And the name hides a smiling face: **AuA**.

**AuA — All approved, all accomplished.**

Our aspiration is to return human attention to creativity, thinking and life.

[Full brand story](BRAND_STORY.md) · [中文品牌故事](BRAND_STORY.zh-TW.md)

## Project status and rights

Developed under [ForGoodDevelop](https://github.com/ForGoodDevelop). Public documentation is a portfolio preview; source and binary release are pending. No open-source license has been selected. See [security](SECURITY.md) and [third-party notices](THIRD_PARTY_NOTICES.md).

