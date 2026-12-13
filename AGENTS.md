# Repository agent guidance

Follow SS-MDREC-001 in Solid-soup/layer-energy-platform (proposed PR #1678) and existing local governance. Resolve current HEAD, open PRs and exact-head CI before changes. Recover historical implementation before rebuilding.

## Product and verification rules
Python >=3.10; install python -m pip install -e .; inspect CI for exact test invocation and run both dependency-free and optional MILP configurations (milp extra). Preserve docs/evidence-rules.md, CONTROL_PATH_ENABLED=False, operator_decision_required=True and tests/test_no_control_path.py. Research demonstrator only: synthetic inputs, simulated unvalidated results, no operational readiness or military validation. Preserve independent repository boundaries and human decision authority. No operational actuation or unauthorized deployment.

## Execution and handoff
Inspect manifests and CI, reproduce failures, fix root causes, add regression tests, commit scoped changes and prefer existing PRs. Verify exact-head CI and independent review before integration. No secrets, destructive operations or unauthorized release. Record actual tests, SHA, PR, evidence, blockers and next executable action. Continue independent approved work if blocked.
