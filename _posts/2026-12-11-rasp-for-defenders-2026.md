---
layout: post
title: "RASP for Defenders: What a 195-Test Offensive Checklist Reveals About Your SDK"
date: 2026-12-11
description: "Inverting 195 bypass tests into 10 procurement questions, five failure patterns, and a regression cadence your team can run."
categories: [mobile-security, rasp, defenders]
image: /Medium-personal-post/assets/images/rasp-for-defenders-2026-cover.jpg
---

# RASP for Defenders: What a 195-Test Offensive Checklist Reveals About Your SDK

**Inverting 195 bypass tests into 10 procurement questions, five failure patterns, and a regression cadence your team can run.**

Your RASP vendor's architecture diagram is a claim. It describes intent: layers, modes, telemetry. What it cannot tell you is what happens when a modern evasion stack runs against the app you shipped.

The measurement exists. It just lives on the offensive side: a [195-test checklist](https://github.com/xaferima/Mobile-App-RASP-Pentesting-Checklist), field-validated against production apps protected by commercial RASP on Android and iOS. The [architecture post](https://xaferima.github.io/Medium-personal-post/mobile-security/rasp/appsec/fintech/2026/11/12/rasp-architecture-modes-2026.html) covered what RASP claims to do. The [checklist post](https://xaferima.github.io/Medium-personal-post/mobile-security/rasp/pentesting/checklist/2026/11/22/rasp-pentesting-checklist-2026.html) covered how to test it. The full inventory (11 sections, test counts, priority) lives in both.

This post does not repeat it. Instead of asking *what should we test*, it asks *what does each failure require from the team that owns the SDK*.

This is written for the people who own that answer: AppSec leads, mobile security engineers, and fintech teams deploying RASP under regulatory pressure. It is not a vendor comparison. No product is named, and no vendor was involved.

---

## Five Ways RASP Fails Open

The checklist has eleven sections. Six of them are High or Medium priority: fingerprinting, static analysis, anti-debugging, emulator detection, repackaging, reporting. They shape the engagement but rarely decide whether the control holds. The five below are where deployments fail open, and each one generates one of the ten questions in the next section.

| Critical Section | What Fails Open | What It Requires From Your SDK |
|---|---|---|
| Setup & evasion stack | Instrumentation never attaches; the app looks clean because nothing was tested | A validation mode your team can run without the vendor |
| Root / OS integrity | One hiding layer defeats a single-signal detector | ≥3 correlated independent signals plus server-side attestation |
| Anti-hooking | Detection watches Frida's default port and misses the artifacts | Continuous scanning of `maps`, file descriptors, thread names, `/data/local/tmp` |
| Certificate pinning | Any universal unpin script defeats it | A per-domain implementation map with a documented fallback |
| Validation | A bypass works at 10:00 and fails at 10:15 | Regression every release and after every OS update |

The other six sections are mapped and linked in the checklist post. They matter for coverage, not for deciding whether the control works.

---

## The Ten Questions

Ask these on the next vendor call. Score every answer as **documented**, **demonstrated**, or **aspirational**. The last category is a finding.

| # | Question | Why It Matters | Good Answer Signal |
|---|---|---|---|
| 1 | Which of the seven protection layers do you cover, and in which mode per layer: monitor, soft-block, hard-block, or backend report? | A layer in monitor-only mode cannot stop anything. Mixed modes are normal; undocumented modes are not. | A per-layer matrix with the mode documented in config or contract |
| 2 | How many independent signals do you correlate for root and jailbreak detection, and which are hardware-backed? | One hiding layer defeats a single-signal detector. | ≥3 independent signals, with attestation verified server-side |
| 3 | Which artifact surfaces do you inspect for hooking, and do you scan continuously or only at startup? | Port-only detection misses `maps`, file descriptors, thread names, and `/data/local/tmp`. | An enumerated surface list and continuous checks, not a one-shot at launch |
| 4 | Do you verify pinning per domain across NSC, OkHttp, custom `TrustManager`, and native SSL, and is there a documented fallback? | Pinning implementations differ; a universal unpin script defeats generic pinning. | A per-domain coverage map, tested per implementation type, with a fallback path |
| 5 | Can we run your validation mode inside our own regression suite, and will you share a detector inventory we can map to the 195 tests? | Validation is dynamic; a one-time certification rots within a quarter. | A QA/validation mode and a detector inventory shared under NDA |
| 6 | Is detection telemetry signed, versioned, and exportable to our SIEM? What is the event schema and delivery guarantee? | If signals cannot reach your risk engine, the control is local theater. | Signed events, a stable schema, and documented latency and retry behavior |
| 7 | Which decisions can be enforced server-side, and what happens when the device goes offline mid-session? | Client-only enforcement is bypassable; server-side risk decisions survive tampering. | A risk API, step-up authentication integration, and a defined offline policy |
| 8 | What is your false-positive SLO, and how do you handle custom ROMs, accessibility services, and developer builds? | Security that blocks legitimate users gets disabled by the business. | A published SLO, an allowlisting workflow, and FP reporting segmented by user type |
| 9 | What is your SLA from stable OS release to detector update for new Android/iOS versions and new hooking frameworks? | Detectors silently stop firing after major OS updates. | Concrete day counts, a public changelog, and regression notes per release |
| 10 | Do you verify integrity for hybrid frameworks (Flutter's `libapp.so`, React Native bundles, Kotlin Multiplatform modules), or only native binaries? | 2026 apps ship hybrid; protection that ignores `libapp.so` protects nothing. | Framework-specific integrity checks, documented per framework |

Questions 1 to 5 come directly from the five failure patterns below. Questions 6 to 10 decide whether the control survives contact with operations: telemetry, enforcement, false positives, maintenance, and the frameworks your app actually ships.

Two answers should stop the conversation immediately. If the vendor cannot enumerate the modes per layer (question 1), you are buying a black box. If they cannot share a detector inventory (question 5), you cannot verify anything, and neither can your next pentest.

---

## The Failure Patterns in Detail

### 1. Instrumentation That Never Attaches

Most checklist failures start before the target app is touched. The device stack is misconfigured: Zygisk does not inject, LSPosed scope is empty, the hiding module does not cover the target package, or the attestation simulator never starts. The app then looks clean. It is not clean; the test never ran.

That is why Section 1 of the checklist carries 22 tests and a pre-flight script. Before any finding counts, the stack has to prove itself: `zygiskd status` returns `inject_state:1`, the target process shows the expected modules in `/proc/self/maps`, and Frida attaches on the configured port. A failure here invalidates every result downstream.

For defenders, the same logic applies in reverse. If the only way to validate a detector is "install the app and hope it blocks", your QA cannot distinguish a control that holds from a test that never executed. Ask for a validation mode: a documented path to trigger the engine's detections in a controlled build. Without it, question 5 above is unanswerable. The vendor knows it.

### 2. Root Detection That Trusts a Single Signal

`su` detection is trivial to bypass in isolation. A single check for root binaries, or a single build-property test, is removed by one hiding layer. Production RASP knows this and correlates: root binaries, `ro.build.tags`, SELinux state, verified boot, attestation verdicts, and whether the root manager app is visible to the target.

The checklist treats root as a stack problem for the same reason. Every layer (root solution, Zygisk injection, LSPosed scope, app hiding, attestation spoofing) has to hold at once; one weak layer re-arms the whole set of checks. An attacker who hides the manager but leaves a dirty `maps` entry fails.

The defensive requirement is the mirror image: **correlate at least three independent signals, and verify attestation server-side**. A Play Integrity verdict evaluated only on the device is hooked like any other function. Server-side verification is the difference between a risk signal and a decorative boolean.

### 3. Hook Detection That Only Watches the Port

An active Frida session is visible in more places than the port it listens on: open file descriptors, `/proc/self/maps`, thread names, D-Bus sockets on older versions, agent files under `/data/local/tmp`. A detector that checks only the default port misses a rebuilt agent with a renamed server and a custom port, which is exactly what a prepared attacker runs.

Section 5 of the checklist walks each detection surface with a corresponding evasion, and Section 10 verifies the result from the target process's point of view, not the tester's. Defensively, the question is not "do you detect Frida?" but **which surfaces do you inspect, how often, and from which process?** A startup-only check is a one-time gate; a continuous monitor is a control.

Because on-device detection is always best-effort against a determined attacker, the backend has to consume the telemetry. A device that reports clean and behaves anomalously is still a risk, and only the server can see the behavior.

### 4. Pinning Without an Implementation Map

Pinning fails the same way everywhere: a team starts with a universal unpin script and hopes. The checklist inverts the order: identify, then bypass, then document a fallback. Identification matters because the implementations differ: Network Security Config, OkHttp's `CertificatePinner`, a custom `TrustManager`, or native OpenSSL/BoringSSL. Each requires a different hook point.

The deliverable of a real pinning test is a per-domain map: which domains are pinned, with which implementation, whether the pin is enforced in the native layer, and which fallback applies where no bypass works, such as `r0capture` or socket-level hooking. A single "pinning bypassed" checkbox says nothing about the domain that carries the transaction.

Defensively, ask for the same map. Pinning on the API host does nothing if the CDN or the identity provider is unprotected; a pin that one script can disable is a speed bump. **Per-domain coverage, implementation type, and a documented fallback** are the minimum evidence.

### 5. Validation Treated as a Launch Gate

A bypass that works at 10:00 can fail at 10:15. RASP telemetry is dynamic: some controls re-arm after an anomaly window, vendor rules update, and attestation verdicts change with device state. A one-time certification, such as a pentest signed at launch, rots within a quarter.

Section 10 exists because of this. It provides a re-check loop: artifact scans, `zygiskd status`, LSPosed directory checks, logcat monitoring for detection events, and a documented iteration path when a control trips. The section most checklists omit is the one that separates a real finding from a false negative.

The defensive version is a regression suite. Run the critical sections on every release; commission an external validation quarterly; re-baseline two weeks after every major OS update, when detectors silently stop firing. If your vendor's detector inventory is not mapped to a test you can re-run, you are not operating a control. You are remembering one.

---

## The Integration Model Decides Your Blind Spots

The checklist is vendor-agnostic on purpose. The integration model is not: it determines where your visibility ends and which of the ten questions matter most.

| Model | Structural Blind Spot | What to Require |
|---|---|---|
| Build-time fusion | You cannot see or instrument initialization; detectors run before your code | A validation mode and a detector inventory mapped to the checklist |
| SDK integration | Initialization gaps: if the SDK never starts, no detector runs | A documented init contract and startup checks in your build pipeline |
| Hybrid | Two control planes and policy drift between them | One event schema and one owner for the combined coverage |

Build-time fusion is the easiest to deploy and the hardest to inspect: no code changes, automatic initialization, and a black box that runs before your first line of code. SDK integration gives you control over initialization and feature flags, but it can also fail open. Hybrid deployments combine both planes and add the most common failure of all: policy drift between build-time rules and runtime configuration.

Whatever the model, the requirement is the same: an inventory of detectors and a way to trigger them in a build you control. That is the thread running through every question above.

---

## What Changes in 2026

Four shifts are changing the answers to the ten questions.

**Behavioral detection replaces signatures.** On-device models now watch touch and gesture dynamics, sensor fusion, and typing cadence to separate humans from automation. They catch novel frameworks that signature matching misses, and they change the false-positive equation, which is why question 8 asks for segmented FP reporting rather than a single number.

**Generative AI is now part of the app surface.** Apps embed LLMs in chatbots, KYC document processing, and onboarding. That adds prompt-injection detection, deepfake and injection-attack detection in biometric flows, and integrity checks for on-device model weights. A RASP that protects the binary but not the onboarding pipeline protects the wrong asset.

**The protection layers have expanded.** Biometric presentation-attack detection, screen privacy, overlay and accessibility abuse detection, remote-access detection, and automation detection are now part of mature deployments. Most of these are newer than the classic RASP feature list, and all of them matter in fintech.

**The framework layer moved too.** Flutter ships compiled Dart in `libapp.so`; React Native ships bundles and Hermes bytecode; Kotlin Multiplatform ships shared native modules. An engine that verifies only Android/iOS binaries is verifying the shell. Question 10 exists because the app you shipped is probably hybrid.

---

## Operationalizing the Checklist

A checklist is a one-time measurement. A RASP control is a moving target: OS releases, new hooking frameworks, and vendor detector updates change the answer every quarter. Teams that get value from RASP treat the 195 tests as a *regression suite*, not a launch gate.

Four metrics make the regression suite actionable:

| Metric | What It Measures | Healthy Signal | How to Produce It |
|---|---|---|---|
| Time-to-bypass (TTB) | How long the fixed evasion stack takes to defeat the current build | Rises release over release, meaning the control is getting harder to defeat; a flat line means detector stagnation | Re-run the five Critical sections every release with a fixed stack and time the first successful bypass |
| Detector coverage | Share of the 195 tests the SDK actually stops | Full coverage of the Critical sections, documented per layer | Map the vendor's detector inventory to checklist sections; every gap is a finding |
| False-positive rate | Legitimate sessions blocked or warned | Inside your support budget, segmented by ROM, accessibility use, and dev builds | Sample blocked sessions weekly and classify them |
| Telemetry latency | Time from in-app detection to the backend decision | Fast enough for the decision it feeds; step-up auth needs seconds | Trace one synthetic detection event end to end |

Cadence beats intensity. Run the critical sections on every release, commission an external validation quarterly, and re-baseline two weeks after every major OS update, which is when detectors silently stop firing. Assign ownership the same way: the mobile team runs the suite, security owns the mapping, and the vendor supplies the validation mode that makes both possible.

A RASP that passes once is a procurement checkbox. A RASP that is re-tested on a schedule is a control.

---

## Final Verdict

The checklist was built to attack RASP. Inverted, it becomes something less common: an evidence matrix for the teams buying and operating it. Five failure patterns produce five requirements. Ten questions turn those requirements into a vendor conversation. Four metrics keep the answers honest after the contract is signed.

None of this makes RASP unnecessary. RASP remains a necessary layer for high-value mobile apps; the architecture post covers why. What the offensive checklist shows is that the layer is only as good as its weakest signal and its last regression run.

Vendor documentation describes intent. A regression suite measures reality. **Buy the second one.**

The full checklist (Markdown, Excel tracker, and helper scripts) is open source at:

**[github.com/xaferima/Mobile-App-RASP-Pentesting-Checklist](https://github.com/xaferima/Mobile-App-RASP-Pentesting-Checklist)**

---

*This is not a sponsored post. No RASP vendor was involved. All testing referenced here was performed on researcher-owned devices against applications with written authorization.*
