# code-alignment — wasm4pm-compat v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/wasm4pm-compat`
- Branch at generation: main
- HEAD: 163c56983594847a2b2581d64ae6dd6bf0083101
- Tracked files: 2270
- Tracked docs markdown: 128

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `Justfile`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 25
- `.cargo`: 1
- `.chatmangpt`: 4
- `.ggen`: 20
- `.github`: 21
- `AGENT_REPORTS`: 4
- `adapters`: 3
- `archive`: 83
- `audits`: 42
- `benches`: 4
- `bindings`: 11
- `c8-adversary`: 3
- `c8-instruments`: 3
- `c8-market`: 4
- `c8-receipts`: 9
- `c8-time`: 4
- `checkpoints`: 7
- `compatibility`: 1
- `docs`: 143
- `ecosystem`: 1
- `emitted`: 86
- `examples`: 57
- `ggen`: 306
- `gymact-rs`: 10
- `ocel`: 1
- `paper`: 32
- `phd-thesis`: 4
- `python`: 13
- `receipts`: 10
- `research`: 1
- `scripts`: 68
- `src`: 105
- `tests`: 1093
- `wasm4pm-compat-lsp`: 9
- `wasm4pm-compat-ts`: 35
- `wasm4pm-compat-wasm`: 8
- `web`: 39

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.10.12`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/wasm4pm-compat
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
