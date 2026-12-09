# Comprehensive AGT-derived Qortara Governance (architecture candidate)

**Public-safe architecture document; no source migration or AGT fork performed.**

Current `qortara-governance` README describes a LangChain/LangGraph dispatch adapter using Microsoft's AGT as pinned dependencies, not a complete maintained derivative. Owner target is broader AGT capability inheritance with sustainable upstream synchronization. Upstream repository `microsoft/agent-governance-toolkit` is MIT (retain license/notice and original attribution when using code). Source snapshot observed `2a3d2529f5ab5584dca18af397f9ef13b1dee27e`, not a tagged released package version.

Evaluate all upstream packages/languages/runtime interfaces and current Qortara hosted AG implementations against the exact upstream revision and Qortara target. Candidate mechanisms: (A) continue dependency + own packages for selected coverage, (B) tracked fork with regular upstream merges, (C) subtree/import of selected upstream modules retaining original authors and license, (D) API-bound composition. Do not choose until scoring maintainability, security patch latency, provenance, upstream synchronization, runtime parity, public/private IP boundaries and distribution compatibility.

Review source AGT changes/issues and existing Qortara Governance #26 and #43, the open public adapter PRs, and Qortara hosted proprietary sidecar/platform surfaces before declaring missing capabilities. Never copy private code into a public repo. Do not copy AGT wholesale merely to satisfy the word 'fork'.

Completion requires a selected architecture ADR, ownership map, compatible source inclusion/licensing, upstream rebase procedure, contract tests of native AGT behavior, framework dispatch negative controls, and explicit independent review/approval. Local exploratory test results cannot establish complete product readiness.
