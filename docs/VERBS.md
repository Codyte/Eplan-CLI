# Eplan-CLI Verb Reference

Auto-generated from canonical `VerbRegistry`. Every mutating verb is dry-run by default (`--apply` required).

## Summary

| Verb | Ring | Family | Writes | Summary |
|---|---|---|---|---|
| `version` | 0 | infra | no | Return Eplan-CLI version, verb count, runtime, and output budget. |
| `env` | 0 | infra | no | Detect installed EPLAN Platform/P8/Pro Panel versions, directories, API DLLs/XML docs, and running processes. |
| `diag` | 0 | infra | no | Single-call Ring-0 boot diagnostic: CLI version, EPLAN installs, live processes, offline data, and next actions. |
| `doctor` | 0 | infra | no | Run full environment health checks (EPLAN installs, API XML docs, O_Data fixtures, ELC license files, output cap). |
| `help` | 0 | infra | no | List verbs, search by PT/EN intent (--search), print machine-readable catalog (--json), or emit compact verb schema (--schema). |
| `capabilities` | 0 | infra | no | Machine-readable verb matrix (ring, family, writes) plus live EPLAN host availability. |
| `changelog` | 0 | infra | no | Search CHANGELOG.md entries by version (--since), verb (--verb), or keyword (--search). |
| `feedback` | 0 | infra | yes | Draft, inspect, or submit structured field feedback using CliFeedbackEngine (dry-run unless --apply). |
| `licenses` | 0 | infra | no | Show license status and machine id; --activate performs the one-time online activation. |
| `daemon` | 0 | infra | no | Report local CLI daemon status (Ring-0 fast-start helper). |
| `project-info` | 0 | project | no | Inspect an offline EPLAN .elk/.edb project (ProjectInfo.xml metadata, multilingual description, structure, file inventory, and EC configurator JSON summary). |
| `project-read` | 0 | project | no | Read offline .edb table rows, summaries, or raw records without an EPLAN license. |
| `project-catalog` | 0 | project | no | Query EPLAN Projects.db SQLite catalog (auto-discovers O_Data if --file omitted). |
| `archive-inspect` | 0 | archive | no | Inspect a .zw1/.zw9 7z archive offline, detecting .elk/.edb and reading ProjectInfo.xml in memory. |
| `archive-extract` | 0 | archive | yes | Safely extract a .zw1/.zw9 archive with zip-slip, overwrite, and .lck guards (dry-run default; --apply). |
| `dict-search` | 0 | translation | no | Search Translate.db dictionary, NonTranslatedWords, LockedTerm, or coverage stats. |
| `macro-inspect` | 0 | macro | no | Inspect EPLAN PXF graphics (.ema/.ems/.emp macros, .f* forms, .fn1 plot frames, .fc2 contours): metadata, variants, layers, symbol libs, object counts. |
| `macro-preview` | 0 | macro | yes | Render SVG previews for EPLAN macros (.ema/.ems/.emp: operator,layers,bounds,wiring) or .elk/.edb schematic pages (operator,qa). |
| `edz-inspect` | 0 | macro | yes | Inspect .edz archive/folder (assets, thermal/mechanical, gaps) or validate/edit parts XML (XPamExportXml). |
| `scheme-inspect` | 0 | config | yes | Inspect EPLAN XML schemes (CAT/MOD/SETTING) or generate/validate label schemes (--spec). |
| `api-catalog` | 0 | api | no | Query all local EPLAN API XML docs (auto-discovered Eplan.EplApi.*.xml) offline. |
| `script-gen` | 0 | api | yes | Generate headless-safe EPLAN C# scripts or validate an existing .cs script offline (--check [--strict]). |
| `io-manifest` | 0 | ecosystem | yes | Export or cross-audit io-manifest/v1 PLC I/O signals from .elk/.edb, CSV, TSV, AML/XML, or JSON. |
| `snapshot` | 0 | snapshot | yes | Create a deterministic eplan-snapshot/v1 JSON snapshot of a project, macro, EDZ, scheme/XML, or folder. |
| `diff` | 0 | snapshot | no | Compare two eplan-snapshot/v1 JSON files or auto-snapshot and diff two EPLAN paths. |
| `index-sync` | 0 | index | yes | Scan EPLAN files into a SHA-256 cached local index (skips unchanged files). |
| `index-query` | 0 | index | no | Query the cached EPLAN file index by substring, kind, or SHA-256 duplicates. |
| `rules-check` | 0 | qa | no | Run QA rules EPL001-EPL017 (incl. offline .elk/.edb audit, IEC/NFPA, macro bounds) on a project, macro, XML, or folder. |
| `export-doc` | 0 | export | yes | Generate a deterministic Markdown report for an EPLAN project, macro, or folder. |
| `bridge` | 1 | bridge | yes | Ring-1 EPLAN bridge: CommandLineActions and object ops; write ops preview until --apply. |

## `version`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Return Eplan-CLI version, verb count, runtime, and output budget.
- **Usage:** `eplan version`
- **Example:** `eplan version`

## `env`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Detect installed EPLAN Platform/P8/Pro Panel versions, directories, API DLLs/XML docs, and running processes.
- **Usage:** `eplan env [--redact]`
- **Example:** `eplan env --redact`

## `diag`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Single-call Ring-0 boot diagnostic: CLI version, EPLAN installs, live processes, offline data, and next actions.
- **Usage:** `eplan diag [--brief] [--redact]`
- **Example:** `eplan diag --brief`
- **Options:**
  - `--brief` (`flag`): Return compact boot summary.

## `doctor`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Run full environment health checks (EPLAN installs, API XML docs, O_Data fixtures, ELC license files, output cap).
- **Usage:** `eplan doctor [--redact]`
- **Example:** `eplan doctor --redact`

## `help`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** List verbs, search by PT/EN intent (--search), print machine-readable catalog (--json), or emit compact verb schema (--schema).
- **Usage:** `eplan help [verb] [--json] [--search <query>] [--ring 0|1] [--schema] [--markdown]`
- **Example:** `eplan help --search macro`
- **Options:**
  - `--json` (`flag`): Return structured JSON catalog (always JSON).
  - `--search` (`query`): Filter verbs by PT/EN keyword.
  - `--ring` (`int`): Filter verbs by ring (0 or 1).
  - `--schema` (`flag`): Emit compact < 2 KB runnable schema for a specific verb.
  - `--markdown` (`flag`): Emit Markdown verb reference for docs/VERBS.md.

## `capabilities`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Machine-readable verb matrix (ring, family, writes) plus live EPLAN host availability.
- **Usage:** `eplan capabilities [--search <query>] [--ring 0|1] [--verb <name>]`
- **Example:** `eplan capabilities --ring 0`
- **Options:**
  - `--search` (`query`): Filter verbs by keyword.
  - `--ring` (`int`): Filter verbs by ring.
  - `--verb` (`verb`): Inspect a single verb capability.

## `changelog`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Search CHANGELOG.md entries by version (--since), verb (--verb), or keyword (--search).
- **Usage:** `eplan changelog [--since X.Y.Z] [--verb NAME] [--search TERM] [--max N] [--full]`
- **Example:** `eplan changelog --max 5`
- **Options:**
  - `--since` (`semver`): Filter entries since version X.Y.Z.
  - `--verb` (`verb`): Filter entries mentioning a verb.
  - `--search` (`query`): Filter entries by text.
  - `--max` (`int`): Maximum number of releases to return.
  - `--full` (`flag`): Include full entry text.

## `feedback`

- **Ring:** 0 · **Family:** infra · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Draft, inspect, or submit structured field feedback using CliFeedbackEngine (dry-run unless --apply).
- **Usage:** `eplan feedback [--draft] [--file FILE] [--note TEXT] [--title TEXT] [--out FILE] [--redact] [--apply]`
- **Example:** `eplan feedback --draft --out workspace/feedback.md`
- **Options:**
  - `--draft` (`flag`): Generate a local feedback draft merging telemetry.
  - `--file` (`path`): Path to filled feedback markdown.
  - `--note` (`text`): Inline feedback note.
  - `--title` (`text`): Short title for inline note.
  - `--out` (`path`): Output path for --draft.

## `licenses`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Show license status and machine id; --activate performs the one-time online activation.
- **Usage:** `eplan licenses [--activate]`
- **Example:** `eplan licenses`
- **Options:**
  - `--activate` (`flag`): Activate this license online now.

## `daemon`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Report local CLI daemon status (Ring-0 fast-start helper).
- **Usage:** `eplan daemon [status]`
- **Example:** `eplan daemon status`

## `project-info`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Inspect an offline EPLAN .elk/.edb project (ProjectInfo.xml metadata, multilingual description, structure, file inventory, and EC configurator JSON summary).
- **Usage:** `eplan project-info <path.elk|dir.edb> [--lang pt_BR] [--max 15] [--all-props] [--details]`
- **Example:** `eplan project-info sample.elk --lang pt_BR --details`
- **Options:**
  - `--file` (`path`): Path to .elk file or .edb directory.
  - `--lang` (`lang`): Preferred language code (default pt_BR).
  - `--max` (`int`): Max largest .edb files to list (default 15).
  - `--all-props` (`flag`): Include custom properties outside IDs 10001-10044 (max 60).
  - `--details` (`flag`): Add offline object counts (pages, functions, connections, articles) read from the .edb tables.

## `project-read`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Read offline .edb table rows, summaries, or raw records without an EPLAN license.
- **Usage:** `eplan project-read <elk|edb|dir> [--tables] --table <name> [--fields k1,k2] [--summary] [--unplaced] [--search q] [--class N] [--max 20]`
- **Example:** `eplan project-read sample.elk --table function --search K1 --fields id,dt,page,symbol,pins`
- **Options:**
  - `--file` (`path`): .elk file, .edb dir, or parent dir.
  - `--table` (`name`): Table or virtual view: bom,cable (bare lists tables).
  - `--tables` (`flag`): List readable tables and counts.
  - `--props` (`ids`): Property ids (csv).
  - `--fields` (`keys`): Row keys, e.g. id,dt,page.
  - `--summary` (`flag`): Counts only (no rows).
  - `--unplaced` (`flag`): Unplaced functions.
  - `--search` (`text`): Substring filter.
  - `--class` (`int`): Object class id.
  - `--lang` (`lang`): Default pt_BR.
  - `--max` (`int`): Rows per call (default 20, max 200).
  - `--offset` (`int`): Skip N matches (use nextOffset).
  - `--names` (`flag`): Resolve property names via API XML.
  - `--raw-id` (`int`): Hex/ASCII dump + bags of one id.

## `project-catalog`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Query EPLAN Projects.db SQLite catalog (auto-discovers O_Data if --file omitted).
- **Usage:** `eplan project-catalog [--file Projects.db] [--all-versions] [--search term] [--state val] [--dir text] [--max 50] [--verify-paths]`
- **Example:** `eplan project-catalog --search grinding --verify-paths --max 25`
- **Options:**
  - `--file` (`path`): Path to Projects.db (auto-discovers O_Data).
  - `--all-versions` (`flag`): Aggregate Projects.db across all O_Data versions.
  - `--search` (`query`): Filter by name, path, or STR/INT property.
  - `--state` (`state`): Filter by Project_State (int or substring).
  - `--dir` (`text`): Filter by parent directory name or path.
  - `--max` (`int`): Max projects to return (default 50).
  - `--verify-paths` (`flag`): Check if each Project_Path exists on disk.

## `archive-inspect`

- **Ring:** 0 · **Family:** archive · **Writes:** no (read-only)
- **Summary:** Inspect a .zw1/.zw9 7z archive offline, detecting .elk/.edb and reading ProjectInfo.xml in memory.
- **Usage:** `eplan archive-inspect <file.zw1|file.zw9> [--filter text] [--project-info idx|path] [--max-xml-mb 2] [--lang pt_BR] [--max 50] [--verify]`
- **Example:** `eplan archive-inspect IEC_bas001.zw9 --max 25`
- **Options:**
  - `--file` (`path`): Path to .zw1 or .zw9 archive.
  - `--filter` (`query`): Filter entry paths by substring.
  - `--project-info` (`sel`): Select ProjectInfo.xml by 0-based index or path substring.
  - `--max-xml-mb` (`int`): Max in-memory ProjectInfo.xml MB (default 2, max 16).
  - `--lang` (`lang`): Preferred language for ProjectInfo.xml.
  - `--max` (`int`): Max entries to return (default 50).
  - `--verify` (`flag`): Stream entries in memory to verify decompression/CRC.

## `archive-extract`

- **Ring:** 0 · **Family:** archive · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Safely extract a .zw1/.zw9 archive with zip-slip, overwrite, and .lck guards (dry-run default; --apply).
- **Usage:** `eplan archive-extract <file.zw1|file.zw9> --out <dir> [--filter text] [--if-exists fail|skip|overwrite] [--force] [--max 20] [--apply]`
- **Example:** `eplan archive-extract IEC_bas001.zw9 --out out_dir --apply`
- **Options:**
  - `--file` (`path`): Path to .zw1 or .zw9 archive.
  - `--out` (`path`) (required): Target directory for extraction.
  - `--filter` (`query`): Extract only entries matching substring.
  - `--if-exists` (`mode`): Conflict policy: fail|skip|overwrite (default fail).
  - `--force` (`flag`): Allow extraction when active *.lck files exist inside .edb.
  - `--max` (`int`): Max sample entries in output (default 20).

## `dict-search`

- **Ring:** 0 · **Family:** translation · **Writes:** no (read-only)
- **Summary:** Search Translate.db dictionary, NonTranslatedWords, LockedTerm, or coverage stats.
- **Usage:** `eplan dict-search [--file Translate.db] [--table translations|non-translated|locked-terms] [--query text] [--exact] [--lang code] [--cols list|all] [--missing-in lang] [--ref-lang lang] [--stats] [--max 25] [--offset 0]`
- **Example:** `eplan dict-search --missing-in pt_BR --ref-lang en_US --max 25 --offset 0`
- **Options:**
  - `--file` (`path`): Translate.db path (auto-discovers O_Data).
  - `--table` (`name`): translations|non-translated|locked-terms.
  - `--query` (`query`): Search text (substring or --exact).
  - `--exact` (`flag`): Exact case-insensitive match instead of LIKE.
  - `--lang` (`lang`): Filter language code (e.g. pt_BR).
  - `--cols` (`list`): Display languages: comma list or 'all'.
  - `--missing-in` (`lang`): Entries missing translation in language.
  - `--ref-lang` (`lang`): Require non-empty text in reference lang.
  - `--stats` (`flag`): Counts and per-language coverage only.
  - `--max` (`int`): Max rows (default 25, max 200; uncapped with --out-file).
  - `--offset` (`int`): Skip N rows (use nextOffset).

## `macro-inspect`

- **Ring:** 0 · **Family:** macro · **Writes:** no (read-only)
- **Summary:** Inspect EPLAN PXF graphics (.ema/.ems/.emp macros, .f* forms, .fn1 plot frames, .fc2 contours): metadata, variants, layers, symbol libs, object counts.
- **Usage:** `eplan macro-inspect <file> [--details]`
- **Example:** `eplan macro-inspect part.ema --details`
- **Options:**
  - `--file` (`path`): PXF file path (.ema/.ems/.emp/.f*/.fn1/.fc2).
  - `--details` (`flag`): Include per-variant connection points, placeholders, and P*/A* attributes.

## `macro-preview`

- **Ring:** 0 · **Family:** macro · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Render SVG previews for EPLAN macros (.ema/.ems/.emp: operator,layers,bounds,wiring) or .elk/.edb schematic pages (operator,qa).
- **Usage:** `eplan macro-preview <file> [--page <sel>] [--spec <spec.json>] [--out <dir-or-svg>] [--variant <id|all>] [--views <list|all>] [--no-svg] [--apply]`
- **Example:** `eplan macro-preview part.ema --out preview/ --apply`
- **Options:**
  - `--file` (`path`): Macro (.ema/.ems/.emp) or project (.elk/.edb) path.
  - `--page` (`page`): Project .elk/.edb: page name, id, or substring (default: first placed).
  - `--out` (`path`): Output directory or .svg file path.
  - `--variant` (`id`): MacroVariant id or 'all' (default: first).
  - `--views` (`list`): Macro: operator,layers,bounds,wiring|all. Project: operator,qa|all.
  - `--no-svg` (`flag`): Emit metrics and hints without writing SVGs.
  - `--spec` (`path`): eplan-spec/v1 JSON: generate <file> (.ema/.ems/.emp) from it, then preview.

## `edz-inspect`

- **Ring:** 0 · **Family:** macro · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Inspect .edz archive/folder (assets, thermal/mechanical, gaps) or validate/edit parts XML (XPamExportXml).
- **Usage:** `eplan edz-inspect <file.edz|dir|parts.xml> [--missing <kinds>] [--max <N>] [--max-parts <N>] [--edits <json> --out <xml> [--apply]]`
- **Example:** `eplan edz-inspect parts.xml --edits edits.json --out parts.new.xml --apply`
- **Options:**
  - `--file` (`path`): EDZ archive, folder of .edz files, or parts XML.
  - `--missing` (`list`): EDZ gap filter: pdf,step,macro,thermal,dimensions,weight,any.
  - `--max` (`int`): Max entries or folder packages (default: 30).
  - `--max-parts` (`int`): Max parts returned (default: 30, max: 500).
  - `--edits` (`path`): Parts XML: eplan-parts-edit/v1 JSON (set, add, remove); "" deletes attr.
  - `--out` (`path`): Parts XML: output path (never overwrites).
  - `--apply` (`flag`): Write --out (default: dry-run).

## `scheme-inspect`

- **Ring:** 0 · **Family:** config · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Inspect EPLAN XML schemes (CAT/MOD/SETTING) or generate/validate label schemes (--spec).
- **Usage:** `eplan scheme-inspect <file.xml> [--search q] [--category c] [--module m] [--type t] [--full] [--max N] | --spec <json> --out <xml> [--sample <xml>] [--bin <dir>] [--apply]`
- **Example:** `eplan scheme-inspect --spec labels.json --out Devices.xml --apply`
- **Options:**
  - `--file` (`path`): Scheme XML file path.
  - `--search` (`query`): Filter settings by keyword.
  - `--category` (`name`): Filter exact <CAT name>.
  - `--module` (`name`): Filter exact <MOD name>.
  - `--type` (`type`): Filter exact <SETTING type>.
  - `--full` (`flag`): Uncap categories, settings, and value lengths.
  - `--max` (`int`): Max settings (default 40; uncapped with --full/--out-file).
  - `--spec` (`path`): eplan-label-scheme/v1 JSON spec path.
  - `--out` (`path`): Spec mode: output XML path (no overwrite).
  - `--sample` (`path`): Spec mode: shipped LabelLog XML for validation.
  - `--bin` (`path`): Spec mode: Bin dir with DataModelu.xml for prop IDs.
  - `--apply` (`flag`): Write --out (default: dry-run).

## `api-catalog`

- **Ring:** 0 · **Family:** api · **Writes:** no (read-only)
- **Summary:** Query all local EPLAN API XML docs (auto-discovered Eplan.EplApi.*.xml) offline.
- **Usage:** `eplan api-catalog [--bin <dir>] [--source <stem|all>] [--search <term>] [--sig <Type.Member>] [--action <name>] [--max <N>]`
- **Example:** `eplan api-catalog --action DeviceList`
- **Options:**
  - `--bin` (`path`): EPLAN Bin directory with XML docs.
  - `--source` (`string`): XML stem (actions, heservices, datamodel, remoteclient, afu, ...) or all.
  - `--search` (`query`): Filter types/actions/methods.
  - `--sig` (`query`): Full overload signatures for Type.Member.
  - `--action` (`name`): Full uncapped docs for one action.
  - `--max` (`int`): Max items returned (default: 30).

## `script-gen`

- **Ring:** 0 · **Family:** api · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Generate headless-safe EPLAN C# scripts or validate an existing .cs script offline (--check [--strict]).
- **Usage:** `eplan script-gen [--template <tpl>] [--name <Action>] [--project <elk>] [--param K=V]... [--out <file.cs>] [--check <file.cs>] [--bin <dir>] [--strict] [--apply]`
- **Example:** `eplan script-gen --template export-pdf --name ExportPdf --param EXPORTSCHEME=Default --out out.cs --apply`
- **Options:**
  - `--template` (`enum`): export-pdf|export-dxf|reports|check|backup|plc-export|parts-list|custom.
  - `--name` (`name`): Declared action name.
  - `--project` (`path`): Target .elk project path.
  - `--param` (`k=v`): Inject/override template parameter KEY=VALUE (repeatable).
  - `--out` (`path`): Output .cs file path.
  - `--check` (`path`): Validate an existing .cs script.
  - `--bin` (`path`): With --check, EPLAN Bin dir containing API XML docs.
  - `--strict` (`flag`): With --check, exit 1 (ok=false) when errors > 0.

## `io-manifest`

- **Ring:** 0 · **Family:** ecosystem · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Export or cross-audit io-manifest/v1 PLC I/O signals from .elk/.edb, CSV, TSV, AML/XML, or JSON.
- **Usage:** `eplan io-manifest <source> [--export] [--audit <ref>] [--strict] [--normalize-address] [--lang <code>] [--out <file.json>] [--apply]`
- **Example:** `eplan io-manifest project.elk --audit tia-manifest.json --normalize-address --strict`
- **Options:**
  - `--export` (`flag`): Emit io-manifest/v1 document.
  - `--audit` (`path`): Cross-audit source against reference io-manifest/v1 JSON.
  - `--strict` (`flag`): Exit 1 when audit finds any defect.
  - `--normalize-address` (`flag`): Normalize IEC/Siemens/DE/AB addresses during --audit.
  - `--out` (`path`): Target JSON path when writing with --apply.
  - `--project` (`string`): Override source.project name.
  - `--lang` (`lang`): Description language for .elk/.edb (default en_US).

## `snapshot`

- **Ring:** 0 · **Family:** snapshot · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Create a deterministic eplan-snapshot/v1 JSON snapshot of a project, macro, EDZ, scheme/XML, or folder.
- **Usage:** `eplan snapshot <path> [--out <file.json>] [--apply]`
- **Example:** `eplan snapshot project.elk --out snap.json --apply`
- **Options:**
  - `--out` (`path`): Write full snapshot JSON here when --apply is set.

## `diff`

- **Ring:** 0 · **Family:** snapshot · **Writes:** no (read-only)
- **Summary:** Compare two eplan-snapshot/v1 JSON files or auto-snapshot and diff two EPLAN paths.
- **Usage:** `eplan diff <left> <right> [--snapshot] [--strict]`
- **Example:** `eplan diff before.json after.json --snapshot --strict`
- **Options:**
  - `--snapshot` (`flag`): Treat inputs as eplan-snapshot/v1 JSON files.
  - `--strict` (`flag`): Exit 1 when snapshots differ.

## `index-sync`

- **Ring:** 0 · **Family:** index · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Scan EPLAN files into a SHA-256 cached local index (skips unchanged files).
- **Usage:** `eplan index-sync <dir-or-file> [--cache <dir>] [--prune] [--apply]`
- **Example:** `eplan index-sync ./projects --prune --apply`
- **Options:**
  - `--cache` (`path`): Override cache directory.
  - `--prune` (`flag`): Remove cached entries whose paths no longer exist on disk.

## `index-query`

- **Ring:** 0 · **Family:** index · **Writes:** no (read-only)
- **Summary:** Query the cached EPLAN file index by substring, kind, or SHA-256 duplicates.
- **Usage:** `eplan index-query [--query <term>] [--kind <project|macro|scheme|archive|edz>] [--duplicates] [--cache <dir>] [--max <N>]`
- **Example:** `eplan index-query --duplicates --kind macro`
- **Options:**
  - `--query` (`text`): Substring filter on name, path, kind, or summary.
  - `--kind` (`string`): Filter by kind: project, macro, scheme, archive, edz.
  - `--duplicates` (`flag`): Group cached entries sharing the same SHA-256 hash.
  - `--cache` (`path`): Override cache directory.
  - `--max` (`int`): Maximum matches or groups to return (1-100).

## `rules-check`

- **Ring:** 0 · **Family:** qa · **Writes:** no (read-only)
- **Summary:** Run QA rules EPL001-EPL017 (incl. offline .elk/.edb audit, IEC/NFPA, macro bounds) on a project, macro, XML, or folder.
- **Usage:** `eplan rules-check <path> [--fail-on <error|warning|info>] [--strict] [--baseline <file.json>] [--all] [--no-fallback] [--ignore-external] [--rule <codes>] [--severity <error|warning|info>] [--max <N>] [--format <json|sarif>]`
- **Example:** `eplan rules-check ./project.elk --fail-on warning --baseline base.json`
- **Options:**
  - `--fail-on` (`level`): CI gate threshold: error, warning, or info (exits 1 if met; overrides --strict).
  - `--strict` (`flag`): Shorthand for --fail-on error.
  - `--baseline` (`path`): Suppress findings matching a prior rules-check JSON (EnvelopeV2 or raw).
  - `--all` (`flag`): Disable 200/rule and --max caps (pair with --out-file for full JSON).
  - `--no-fallback` (`flag`): EPL015 exact structure+location+device resolution only.
  - `--ignore-external` (`flag`): Suppress unresolved external reference summaries (EPL008).
  - `--rule` (`codes`): Comma-separated rule IDs (e.g. EPL001,EPL006).
  - `--severity` (`level`): Filter findings: error, warning, or info.
  - `--max` (`int`): Max inline findings (1-500, default 40).
  - `--format` (`fmt`): Output format: json (default) or sarif.

## `export-doc`

- **Ring:** 0 · **Family:** export · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Generate a deterministic Markdown report for an EPLAN project, macro, or folder.
- **Usage:** `eplan export-doc <path> [--out <file.md>] [--lang <codes>] [--include-svg] [--apply]`
- **Example:** `eplan export-doc ./project.elk --out report.md --lang pt_BR,en_US --apply`
- **Options:**
  - `--out` (`path`): Output Markdown path when --apply is set.
  - `--lang` (`langs`): Language code(s) for multilingual fields (e.g. pt_BR,en_US).
  - `--include-svg` (`flag`): Render operator SVG preview(s) into <out-dir>/svg/ and link in Markdown.

## `bridge`

- **Ring:** 1 · **Family:** bridge · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Ring-1 EPLAN bridge: CommandLineActions and object ops; write ops preview until --apply.
- **Usage:** `eplan bridge --op <op> [--project <elk>] [--arg k=v ...] [--mock] [--apply]`
- **Example:** `eplan bridge --op check --project C:\P\Demo.elk --apply`
- **Options:**
  - `--op` (`op`): Operation; `--op list` shows ops and their keys.
  - `--project` (`path`): Project .elk (same as --arg project=).
  - `--arg` (`k=v`): Op param k=v (repeatable).
  - `--args` (`k=v;k=v`): Op params k=v;k2=v2.
  - `--mock` (`flag`): Mock host.

