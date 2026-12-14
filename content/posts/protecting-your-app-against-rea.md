---
title: Protecting Your Application Against REA
date: 2026-10-28
description: How to protect your application against REA attacks, and prevent someone from stealing your code
tags:
  - AI
  - Tooling
  - Secure-App
image: /images/cover3.png
---
There has been a lot of information and talks about using REA Git Group reverse engineering everything to be able to correct an application, read its binaries, and then be able to recreate it however we want.

There has not been, however, informations we talked about how to protect our applications against this type of attack. After all, we do not want anybody to be poking around our app and identifying how to recreate the apps themselves, so let's dive into it.

The github we will be looking into this article is called [bla - Blind LLM Agents](https://github.com/qybaihe/bla)
I have done some tests myself on an application I own and I have then run the Blah so you do not have to and then compare the results and put them into a graph which will be looking down below for better analysis of what application does.

## What is BLA? 
![[bla-vs-rea-showcase.svg]]
Bla is the defense mechanism that is created when you bundle your app to help obfuscate the application and make it much harder and much more expensive for an attacker to reverse engineer your app.

## What BLA its not
Bla itself does not provide a mechanism to protect the server. It only obfuscates the app for the sole purpose of preventing reverse engineering and making it harder for attackers to reverse engineer the app.
## How BLA works?

## When to use BLA?
You want to use Bla after you have bundled/built your application. Once that is done, you want to run Bla to obfuscate it with extra fake APIs, paths that will make it harder to reverse engineer it.

## Benefits of BLA
The real measured wins ~5× read cost, buried code, fake endpoints, no real API leaks.
Bankrup mode, (Maximum obfuscation) brought cost up to 30x higher.
## Downside of BLA
The honest ones: download weight, static-only, some flags no-op on browser bundles, operationally heavy at max, scores are estimates.

## The Numbers Don't Lie
We can see from the numbers below that in bankrupt mode, token usage and cost will have increased by 30 times, making it much more expensive and much longer to reverse engineer our application.
For a full report on the use check the link below [Full Bla Report Review Comparison](/appendix/bla-rea)

![[Pasted image 20261214225523.png]]

## How to use BLA
build the application→ lint → harden to a mirror → smoke-test → promote, with the balanced/maximum intensity choice.

### Using BLA as a Skill
There is a skill I have made available, which we will be able to run the command using a default Balance mode as well as with a maximum security block Simply style and ask your agent to make your application hard for you. 
Follow the link to download the skill [Bla Hardener Skill Download](/download/skills)
# Running BLA — Command Reference

> **Heads-up on versions.** BLA moves fast and a few flags have drifted between releases. Pin a version so your results are reproducible, and confirm the flags for _your_ version with:
> 
> ```
> npx bla-agents@<version> harden --help
> ```
> 
> The commands below use `3.10.9` (current at time of writing). Everything was validated end-to-end in testing on `3.7.0`.

---

## 0. First-time setup

```
# Needs Node.js >= 22.23.4 (or >= 24). Check:node -v
# Register BLA with your coding agent (one-time):npx -y bla-agents@3.10.9 setup
# Confirm it's wired up correctly:npx -y bla-agents@3.10.9 doctor --verify-handshake
```

## 1. Always build first

BLA hardens **build output**, so produce it before hardening. Hardening is always the **last** step — every rebuild wipes it.

```
npm run build
```

## 2. Lint (catch packaging footguns)

```
npx -y bla-agents@3.10.9 lint .
```

---

## 3. Balanced — the recommended default

Web-friendly size, strong static-analysis resistance.

```
# Preview only — lists what would be processed, writes nothingnpx -y bla-agents@3.10.9 harden . --intensity=balanced --dry-run
# Harden into the .bla-hardened/ mirror (nothing ships yet)npx -y bla-agents@3.10.9 harden . --intensity=balanced
#  --> smoke-test the mirror here: syntax-check + actually boot the app <--
# Promote the hardened files over your real build output (originals backed up)npx -y bla-agents@3.10.9 harden . --intensity=balanced --apply
```

---

## 4. Bankrupt — maximum security

Heaviest decoy/tarpit volume. Reserve for small, high-value artifacts — on a browser bundle it adds a big download cost and some runtime-integrity flags no-op (see notes). Bankrupt can exhaust Node's default heap on multi-MB bundles, so raise it.

```
# bash / macOS / LinuxNODE_OPTIONS="--max-old-space-size=8192" \npx -y bla-agents@3.10.9 harden . \  --intensity=bankrupt \  --self-seal \  --sidecar-entangle \  --exclude "data/*.sqlite,data/**"
# PromoteNODE_OPTIONS="--max-old-space-size=8192" \npx -y bla-agents@3.10.9 harden . --intensity=bankrupt --apply
```

```
# Windows PowerShell — set the heap first, then run$env:NODE_OPTIONS="--max-old-space-size=8192"npx -y bla-agents@3.10.9 harden . --intensity=bankrupt --self-seal --sidecar-entangle --exclude "data/*.sqlite,data/**"
```

---

## 5. Verify & undo

```
# Structural Counter-REA gate check on the outputnpx -y bla-agents@3.10.9 verify .
# Undo an --apply and restore the original build outputnpx -y bla-agents@3.10.9 harden . --restore
```

---

## Flag reference — what each one does

|Flag|What it does|
|---|---|
|`--intensity=<balanced\|bankrupt>`|Picks the hardening profile. `balanced` = web-friendly size; `bankrupt` = heaviest decoy + tarpit volume (the default profile).|
|`--dry-run`|Previews the files BLA would process and writes nothing. Safe to run anytime.|
|_(no flag)_|Writes hardened copies to a `.bla-hardened/` mirror. **Nothing ships** — the real build is still unprotected.|
|`--apply`|Promotes the hardened files over your recognized build output. Never touches source; originals are backed up outside the project.|
|`--restore`|Reverses `--apply`, putting the original build output back.|
|`--self-seal`|Binds covered artifacts with runtime SHA-256 digests (load-time tamper detection). **Node-oriented — may silently no-op on a pure browser bundle** (it did in our test).|
|`--sidecar-entangle`|Same integrity binding across sibling artifacts, so stripping one file fails closed. Same browser-bundle caveat as `--self-seal`.|
|`--exclude "<globs>"`|Skips paths from hardening — e.g. live SQLite DBs that must stay usable. (Confirm support for your version.)|
|`--llm-directives`|Injects aggressive in-band prompt decoys aimed at an AI analyst (off by default). **Use with care** — can read as fabricated legal/safety notices.|
|`--manifest`|Emits an unsigned `.bla-manifest.json` describing what was hardened.|
|`--sign-manifest` + `--manifest-key <pem>`|Adds an Ed25519 signature to the manifest for integrity/provenance.|
|`weaveDecoys: true` _(config/plugin)_|Weaves decoy/opaque branches into the output. On current releases this is a **config key** (e.g. the Vite plugin), not a CLI flag; older CLIs accepted `--weave-decoys`.|

### Helper commands

|Command|Purpose|
|---|---|
|`setup`|Registers BLA's MCP server with your coding agent (one-time).|
|`doctor --verify-handshake`|Confirms the agent↔BLA MCP handshake works.|
|`lint .`|Flags packaging patterns that would block a harden run.|
|`verify .`|Checks the Counter-REA structural gates on hardened output.|

## Appendix

- **Full Bla Report Review Comparison** — For a full report on the use check the link below: [Full Bla Report Review Comparison](/appendix)
- **Bla Hardener Skill** — There is a skill I have made available, which we will be able to run the command using a default Balance mode as well as with a maximum security block. Simply style and ask your agent to make your application hard for you. [Bla Hardener Skill Download](/download/skills)