# Qortara Agent Governance

<p align="center"><img src="assets/brand/qortara-governance-v2.webp" alt="Qortara Agent Governance product emblem" width="190"></p>

**Govern AI agent actions at the point they call tools, with evidence you can inspect.**

AI agents may have broad service credentials while individual tool calls still violate application policy. Qortara Agent Governance seeks to enforce scoped policy decisions at the tool-dispatch boundary, so an agent's reasoning or prompt does not silently authorize a side effect.

**Implemented today:** the public `qortara-governance` repository provides a Python **LangChain/LangGraph dispatch-path enforcement adapter**, currently packaged as `qortara-governance-langchain` **0.2.1 (alpha)**. It uses Microsoft [Agent Governance Toolkit (AGT)](https://github.com/microsoft/agent-governance-toolkit) packages pinned to **4.0.0**. Its current supported scope is narrower than the **planned comprehensive Qortara derivative of AGT**. It is not an independently qualified full toolkit fork or an enterprise production release.

## Contents

- [How it works](#how-it-works)
- [First local use](#first-local-use)
- [Public and hosted boundaries](#public-and-hosted-boundaries)
- [Roadmap: comprehensive AGT inheritance](#roadmap-comprehensive-agt-inheritance)
- [Development and integration](#development-and-integration)
- [Security, licensing and contribution](#security-licensing-and-contribution)

## How it works

The adapter intercepts LangChain `BaseTool.run`/`.arun` and LangGraph `ToolNode` dispatch paths, calls a local or configured policy decision component, and denies disallowed calls before the normal tool body executes. The existing [threat model](docs/security/THREAT-MODEL.md) defines the important limit: **direct calls outside the instrumented framework dispatch path are not protected by this adapter**. Calling this universally bypass-proof would overstate its authority boundary.

AGT is an upstream dependency, not a codebase currently forked or vendored into this repository. The accepted [ADR-0001](docs/adr/0001-agt-foundation-vendoring.md) records the dependency/no-vendor architecture. New owner direction is to evaluate a comprehensive AGT-derived product through a **new governed evolution decision**; it does not retroactively rewrite the accepted ADR or change installed behavior.

## First local use

**Prerequisites:** Python 3.11 or newer, an isolated environment, and an explicitly approved local development setup. The current published Python package metadata identifies version 0.2.1; remote index publication and install were not reverified in this README preparation.

```bash
python -m pip install qortara-governance-langchain==0.2.1
```

A minimal example from the existing integration contract (illustrative until exercised in a pinned environment):

```python
import qortara_governance
from qortara_governance import AgentContext, set_context

qortara_governance.init_agt(agent_id="example-agent", allowed_tools=["search"])
set_context(AgentContext(tenant_id="example-tenant", agent_id="example-agent", session_id="example-session"))
```

**Expected behavior, not observed in this README run:** instrumented tools on the allow-list may execute; denied tool dispatches raise `QortaraPolicyDenied` before their bodies run. Confirm behavior with the package's [tests](packages/qortara-governance-langchain/tests) and [implementation guide](packages/qortara-governance-langchain/README.md). A success return from installation alone is not proof that policy interception is active.

## Public and hosted boundaries

This repository is publicly visible; the owner has directed a proprietary product model for its first-party material. This repository owns integration contracts, framework-specific hooks and local enforcement. The separately operated Qortara platform additionally contains hosted Agent Governance and account-plane code, but hosted tenant authority, billing and proprietary mechanisms are not imported into this public repository merely because they serve the same product. Read the [existing boundary description](docs/ARCHITECTURE-BOUNDARIES.md). The [pinned pre-uplift README](docs/architecture/legacy-readme.md) remains available as historical technical documentation after the controlled migration.

Agent Governance is one of **three sibling Qortara products**, alongside Qortara SDLC and planned Qortara Agent Memory. SDLC has its own *Governance module* and consumes external facts through contracts; that module is not this product or its authorization service.

## Roadmap: comprehensive AGT inheritance

The target is an independently maintained Qortara derivative that can inherit applicable future upstream AGT capabilities without silently copying unqualified source. An architectural inventory must cover policy, identity, runtime enforcement, evidence, adapters, sandboxing, upstream dependency upgrades and source/attribution obligations. The [proposed derivative campaign](docs/architecture/agt-derivative-campaign.md) and [public/proprietary boundary](docs/architecture/license-and-public-boundary.md) are **proposals**, not accepted replacement ADRs or feature claims.

Current Python dependency pins are AGT **4.0.0**. Existing [issue #43](https://github.com/MythologIQ-Labs-LLC/qortara-governance/issues/43) tracks newer upstream qualification. Do not claim compatibility with a newer AGT release solely because its repository exists. Licensing and notices require separate approval before importing any code.

## Development and integration

This Python workspace uses `uv` for dependencies. Consult [`pyproject.toml`](pyproject.toml), the [package source](packages/qortara-governance-langchain) and the [existing compatibility notes](docs/COMPATIBILITY.md). From a checked-out, trusted local source with approved dependencies, package tests can be run with:

```bash
uv run --package qortara-governance-langchain pytest
```

**Not executed during this README review.** The code and API contract at the pinned repository revision take precedence over this explanatory example. Automated workflows must not be triggered for this migration campaign.

## Security, licensing and contribution

**Owner direction: Qortara Agent Governance is proprietary.** The [prospective proprietary terms](LICENSE) and [preserved historical Apache terms](docs/architecture/historical-license-apache-2.0.txt) must be reconciled through ownership and release review before this branch is adopted. Previously granted Apache rights remain intact. Microsoft AGT is independently MIT licensed; its notices and rights must be preserved. Public source visibility is not an open-source grant for new first-party product material. This project does not claim Microsoft endorsement. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and the [current threat model](docs/security/THREAT-MODEL.md). Report vulnerabilities privately, not in public issue bodies.
