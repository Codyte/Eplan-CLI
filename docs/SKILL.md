---
name: eplan
description: >-
  Drive EPLAN P8 / Pro Panel via CLI — offline Ring-0 inspection (.elk/.edb/.zw1/.ema/.edz/XML/SQLite),
  QA rules, io-manifest/v1, and live Ring-1 bridge with <= 9.5 KB JSON and dry-run safety.
allowed-tools: Bash(eplan diag --brief:*) Bash(eplan help:*)
---

> **Reference mirror** — Operating manual shipped inside the official Eplan-CLI installer package (https://startautomation.com.br/eplan-cli/). Do not run commands from this showcase repository without installing Eplan-CLI first.

<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L18     203B  eplan — Eplan-CLI -->
<!--   L22     250B  Boot & Discovery -->
<!--   L29     605B  Verb Families -->
<!--   L36     394B  Rules -->
<!--   L43     720B  Feedback loop (`eplan feedback`) -->
<!-- ======================= END NAV INDEX ======================= -->

# eplan — Eplan-CLI

Ring-0 offline + Ring-1 `bridge` CLI for EPLAN P8/Pro Panel. Docs: [`AGENTS.md`](AGENTS.md), [`references/verb-map.md`](references/verb-map.md), [`docs/VERBS.md`](docs/VERBS.md).

## Boot & Discovery

!`eplan diag --brief`

- Missing? `eplan init --brief` / `pwsh scripts/init.ps1`; license: `eplan licenses`.
- Find: `eplan where <name>`. Verbs: `eplan help --search "<intent>"`, `help --json`, `help <verb> --schema` (< 2 KB).

## Verb Families

- **Projects:** `project-info`, `project-read` (`bom`, `cable`, `--csv`), `project-search`, `-devices`, `-connections`, `-reports`, `-3d`, `-catalog`.
- **QA/Docs:** `io-manifest`, `rules-check`, `snapshot`, `diff`, `export-doc`.
- **Macros/Parts/Panel:** `archive-inspect`/`extract`, `macro-inspect`/`preview`/`export`, `edz-inspect`, `parts-read`/`diff`, `panel-spec`, `scheme-inspect`, `dict-search`, `index-sync`/`query`.
- **Live/MCP:** `bridge --op list`, `api-catalog`, `script-gen`, `batch`, `kb`, `daemon`, `feedback`; prefer `codyte` MCP (`cli_daemon`/`cli_run`/`cli_batch`).

## Rules

- **Dry-run default:** writers preview until `--apply`; readers refuse `--apply` (exit `2`, `needless-apply`).
- **Rings & Lic:** Ring 0 needs no EPLAN license; Ring 1 `bridge` needs licensed EPLAN. Commercial CLI needs `eplan.lic`.
- **Cap:** `<= 9,500 B` inline (use `--summary`, `--fields`, `--out-file`). Never invent flags or unverified facts.

<!-- BEGIN START-CLI FEEDBACK -->
## Feedback loop (`eplan feedback`)

> Full manual truncated to stay <= 3 KB in showcase mirror. Complete package docs: https://startautomation.com.br/eplan-cli/
