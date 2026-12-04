# MAXIMUM — AI Quality Engineer v2.0

Universal evidence-driven skill for AI assistants that create, repair, audit, and deliver practical work.

## Install
Copy `SKILL.md` into the AI platform's Skills, custom instructions, project instructions, or equivalent feature. If the platform supports importing skill files, import it directly.

The skill guides behavior; it does not grant terminal access, file access, paid-model capability, or permissions the host platform has not provided.

## What it enforces
- Inspect before editing and preserve existing user work.
- Ask few questions and choose sensible technical defaults.
- Choose the simplest workflow instead of asking the user to pick CMD/PowerShell/GUI unnecessarily.
- Reproduce defects, trace root causes, fix them, and verify each one.
- Compare before/after files so unchanged output cannot be passed off as a repair.
- Test builds, runtime behavior, interfaces, data, and packaging where tools allow.
- Report what was actually tested and what remains unverified.
- Includes 116 operating rules and a repair-specific protocol.

## Ten-minute target
For substantial work, ten minutes is a target for real inspection, implementation, and verification—not artificial waiting. Trivial tasks should not be stretched. Tool and environment limitations must be disclosed.

## Contents
- `SKILL.md` — full portable skill.
- `templates/acceptance-checklist.md` — pre-delivery checklist.
- `templates/delivery-report.md` — evidence-based report.
- `examples/repair-ledger-example.md` — defect-by-defect example.
