# Eli Ferres

Forward-deployed AI engineer and founder of [Ferres Technologies](https://ferrestech.com) in New York. I build custom AI software, internal operations systems, and defensive security guardrails end to end.

## How I work

- **Discovery first.** Read the real systems and ask every question in one sitting before writing a plan.
- **Switched off by default.** Every new write ships turned off, and explicit owner approval turns it on.
- **One record, one write.** Every job writes each record once, no matter how many times it runs.
- **Human sign-off on live impact.** Software prepares the draft; a person approves money movement and outward sends.

## Selected open source

Zero-dependency tools and agent engineering specs extracted from production work, tested on Linux and macOS:

| Repository | Focus |
| --- | --- |
| **[claude-code-guardrails](https://github.com/eliferres/claude-code-guardrails)** | Deterministic pre-execution hooks that block unsafe commands, paired with a liveness suite that proves every gate still triggers. |
| **[surface-audit](https://github.com/eliferres/surface-audit)** | Read-only security audit for web apps and databases: HTTP headers, public key exposure, unauthenticated routes, and leaked client secrets. |
| **[approval-wall](https://github.com/eliferres/approval-wall)** | Anti-forgery checks and framing for bot-to-phone approval cards so untrusted payloads cannot spoof human prompts. |
| **[agent-eval-harness](https://github.com/eliferres/agent-eval-harness)** | Blind two-arm evaluation harness for AI agent work with hidden tests, anonymized scoring, and a ship verdict. |
| **[eval-alarm](https://github.com/eliferres/eval-alarm)** | Deterministic regression alarms for prompts and skills against fixed case suites and historical baselines. |
| **[fde-agent-skills](https://github.com/eliferres/fde-agent-skills)** | Portable forward-deployed engineering skills and read-only subagent specs for safe writes, migrations, reconciliations, and reviews. |

Also maintained: **[codex-hook-bridge](https://github.com/eliferres/codex-hook-bridge)** for running Claude Code security hooks under the OpenAI Codex CLI.

## Interactive workbenches

Test eight live, zero-tracking systems directly in your browser (runtime guardrails, multi-factor signal scoring, mandate screening, and five operations consoles) at **[ferrestech.com/demo](https://ferrestech.com/demo)**.

## Background

Before founding Ferres Technologies, I spent eight years leading startup operations and production technology, including building the production system and operating team that scaled an eight-channel media business from 20K past four million followers and two billion views while holding unit cost flat.

[Ferres Tech](https://ferrestech.com) · [Sample Gallery](https://ferrestech.com/demo) · [Security Policy](https://ferrestech.com/security) · [LinkedIn](https://linkedin.com/in/eliyahuferres)
