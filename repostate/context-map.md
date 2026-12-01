# Agent context map

Static structural map for `home-config`. [AGENTS.md](../AGENTS.md) sets the repository contract, public-privacy boundaries, and operator instruction standards.

## Start here

| Path | Role | Read when |
| --- | --- | --- |
| [AGENTS.md](../AGENTS.md) | Public-privacy rules, testing/changelog policy, and operator instruction rules | Every session |
| [repostate/context-map.md](context-map.md) | This structural map | Every session |
| [repostate/machine.json](machine.json) | Self-contained workflow state machine (`python3 repostate/repostate.py status`, plus [operator-procedure](workflows/operator-procedure.json)) | Every session |
| [README.md](../README.md) | Overview, local preview commands, and public scope | First orientation |
| [docs/network-admin-plan.md](../docs/network-admin-plan.md) | Implementation plan, verified status, and next operator actions | Before changing scope |
| [CHANGELOG.md](../CHANGELOG.md) | Succinct change log (update on every change) | Before every commit |

## Key areas

- `apps/network-admin/`: Phone-friendly Home/VPN preview app (`npm test`, `npm start`, Node 22+, zero npm deps).
- `network/`: Reusable network designs, `stargate-vpn`, and sanitized `radius-pilot` templates.
- `docs/`: Architecture, staged payload review, and numbered operator procedures.
- `tests/`: Non-root payload unit tests (`PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v`), FreeRADIUS container script, and disposable namespace check.
- `.github/workflows/check.yml`: CI checks for Python tests, `apps/network-admin` tests, shellcheck, FreeRADIUS parser, and disposable Linux namespace tests.
- `.githooks/pre-commit`: Local pre-commit guard (`python3 repostate/repostate.py guard pre-commit`).
