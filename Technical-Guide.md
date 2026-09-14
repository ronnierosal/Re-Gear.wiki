# Re-Gear Technical Guide

Understand how Re-Gear works and what the evidence actually establishes.
For everyday use, start with the [Player Guide](Player-Guide).

## Core guides

- [eGPU lifecycle acceptance matrix](eGPU-Lifecycle) — v0.3.98 baseline,
  production entry points, evidence, failures, owners and next gaps.
- [Architecture and hexagonal layers](Architecture) — policy, ports, adapters
  and production composition.
- [Scripts and CI gates](Scripts-and-CI) — readiness probes versus execution,
  local validation and continuous integration.
- [Current state](Current-State) — evidence status, not the newest version number.
- [Development](Development), [roadmap](Feature-Roadmap), and [issues](Issues-Fixed).
- [Project overview](Project-Overview) and [how Re-Gear works](How-HDM-Works).

## Hardware evidence

- [Evidence ledger](Confirmed-Hardware-Testing)
- Historical [automatic recovery](Ally-X-and-GPD-G1-Automatic-Recovery-Checkpoint),
  [docking incident](Ally-X-and-GPD-G1-Docking-Incident),
  [docking investigation](Ally-X-and-GPD-G1-Troubleshooting), and
  [controller investigation](Raikiri-II-Troubleshooting).

Implemented, simulated, installed and hardware-tested are different states.
A test fixture does not establish native mounting; a single supervised success
does not establish repeatability or other-hardware support. Owning contracts live
in the [complete engineering index](https://github.com/ronnierosal/Re-Gear/blob/main/docs/INDEX.md). The Wiki explains them.
