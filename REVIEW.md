<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/zt-resmp

## What matters

- This remains an independent, dependency-free CLI for machines already running the official ZeroTier daemon, not a daemon fork or replacement.
- Private fleet configuration, API tokens, account identifiers, production node or network identifiers, and internal evidence stay out of the repository.
- Health checks stay read-only unless a command documents a mutation; profile writes default to dry-run and stay atomic and backed up.
- Control-plane `ONLINE`, kernel interface or route state, and a real peer probe remain separate evidence; Legacy Central and New Central remain separate authorities.

## Blocking

- A diff adds a runtime dependency or accepts `ZEROTIER_CENTRAL_TOKEN` as a command-line argument.
- A diff adds private fleet data, a production identifier, an account email, or an internal evidence path.
- A mutation is no longer dry-run by default, atomic, and backed up, or a health check gains an undocumented write.

## Accepted

- Exit `2` is the documented completed-but-failing health-check result, not an operational crash.
- `build/reports/public-check/receipt.json` is ignored machine state, not durable evidence.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `python scripts/check_zt_resmp.py` passes and leaves `build/reports/public-check/receipt.json`; packaging changes add `uv build`, and documentation changes add the private-data scan.
