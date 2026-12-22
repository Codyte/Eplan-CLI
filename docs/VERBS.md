<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L49     139B  Eplan-CLI Verb Reference -->
<!--   L53     5.6K  Summary -->
<!--   L100    221B  `version` -->
<!--   L107    273B  `env` -->
<!--   L114    356B  `diag` -->
<!--   L123    287B  `doctor` -->
<!--   L130    712B  `help` -->
<!--   L143    481B  `capabilities` -->
<!--   L154    613B  `changelog` -->
<!--   L167    1.3K  `feedback` -->
<!--   L189    335B  `licenses` -->
<!--   L198    430B  `daemon` -->
<!--   L207    849B  `project-info` -->
<!--   L220    1.1K  `project-read` -->
<!--   L243    911B  `project-catalog` -->
<!--   L258    917B  `archive-inspect` -->
<!--   L273    893B  `archive-extract` -->
<!--   L287    1.2K  `dict-search` -->
<!--   L306    664B  `macro-inspect` -->
<!--   L317    1.0K  `macro-preview` -->
<!--   L332   1003B  `edz-inspect` -->
<!--   L347    1.2K  `scheme-inspect` -->
<!--   L367    833B  `api-catalog` -->
<!--   L381    1.1K  `script-gen` -->
<!--   L397    979B  `io-manifest` -->
<!--   L412    453B  `snapshot` -->
<!--   L421    458B  `diff` -->
<!--   L431    492B  `index-sync` -->
<!--   L441    739B  `index-query` -->
<!--   L454    1.3K  `rules-check` -->
<!--   L472    665B  `export-doc` -->
<!--   L483    670B  `bridge` -->
<!--   L496    860B  `batch` -->
<!--   L509    544B  `where` -->
<!--   L521    578B  `kb` -->
<!--   L534    1.1K  `parts-read` -->
<!--   L559    677B  `parts-diff` -->
<!--   L574    1.2K  `project-3d` -->
<!--   L593    823B  `macro-export` -->
<!--   L607    771B  `project-search` -->
<!--   L624    889B  `project-devices` -->
<!--   L643    826B  `project-connections` -->
<!--   L661    698B  `project-reports` -->
<!--   L677    985B  `panel-spec` -->
<!-- ======================= END NAV INDEX ======================= -->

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
| `feedback` | 0 | infra | yes | Draft, preview, or send redacted field feedback (dry-run unless --apply). |
| `licenses` | 0 | infra | no | Show license status and machine id; --activate performs the one-time online activation. |
| `daemon` | 0 | infra | no | Keep a warm process for repeated calls (status, start, stop); agents reach it through the codyte MCP server. |
| `project-info` | 0 | project | no | Inspect an offline EPLAN .elk/.edb project (ProjectInfo.xml metadata, multilingual description, structure, file inventory, and EC configurator JSON summary). |
| `project-read` | 0 | project | no | Read offline .edb table rows, summaries, or raw records without an EPLAN license. |
| `project-catalog` | 0 | project | no | Query EPLAN Projects.db SQLite catalog (auto-discovers O_Data if --file omitted). |
| `archive-inspect` | 0 | archive | no | Inspect a .zw1/.zw9 7z archive offline, detecting .elk/.edb and reading ProjectInfo.xml in memory. |
| `archive-extract` | 0 | archive | yes | Safely extract a .zw1/.zw9 archive with zip-slip, overwrite, and .lck guards (dry-run default; --apply). |
| `dict-search` | 0 | translation | no | Search Translate.db dictionary, NonTranslatedWords, LockedTerm, or coverage stats. |
| `macro-inspect` | 0 | macro | no | Inspect EPLAN PXF graphics (.ema/.ems/.emp macros, .f* forms, .fn1 plot frames, .fc2 contours): metadata, variants, layers, object counts; 3D box, mates, drillings. |
| `macro-preview` | 0 | macro | yes | Render SVG previews for EPLAN macros (.ema/.ems/.emp: operator,layers,bounds,wiring) or .elk/.edb schematic pages (operator,qa). |
| `edz-inspect` | 0 | macro | yes | Inspect .edz archive/folder (assets, thermal/mechanical, gaps) or validate/edit parts XML (XPamExportXml). |
| `scheme-inspect` | 0 | config | yes | Inspect EPLAN XML schemes (CAT/MOD/SETTING) or generate/validate label schemes (--spec). |
| `api-catalog` | 0 | api | no | Query local EPLAN API docs offline: signatures with return type and static, action parameters. |
| `script-gen` | 0 | api | yes | Generate headless-safe EPLAN C# scripts or validate an existing .cs script offline (--check [--strict]). |
| `io-manifest` | 0 | ecosystem | yes | Export or cross-audit io-manifest/v1 PLC I/O signals from .elk/.edb, CSV, TSV, AML/XML, or JSON. |
| `snapshot` | 0 | snapshot | yes | Create a deterministic eplan-snapshot/v1 JSON snapshot of a project, macro, EDZ, scheme/XML, or folder. |
| `diff` | 0 | snapshot | no | Compare two eplan-snapshot/v1 JSON files or auto-snapshot and diff two EPLAN paths. |
| `index-sync` | 0 | index | yes | Scan EPLAN files into a SHA-256 cached local index (skips unchanged files). |
| `index-query` | 0 | index | no | Query the cached EPLAN file index by substring, kind, or SHA-256 duplicates. |
| `rules-check` | 0 | qa | no | Run QA rules EPL001-EPL017 (incl. offline .elk/.edb audit, IEC/NFPA, macro bounds) on a project, macro, XML, or folder. |
| `export-doc` | 0 | export | yes | Generate a deterministic Markdown report for an EPLAN project, macro, or folder. |
| `bridge` | 1 | bridge | yes | Ring-1 EPLAN bridge: CommandLineActions and object ops; write ops preview until --apply. |
| `batch` | 0 | agent | yes | Run many verbs in one process (one bridge start); `$ref:ID.path` or `key=$ref:ID.path` passes a result on. |
| `where` | 0 | agent | no | Find projects, macros, parts and archives by name in EPLAN data folders and the current directory. |
| `kb` | 0 | agent | no | Read the shipped docs by file, section or search term. |
| `parts-read` | 0 | parts | no | Search and read parts master data offline (.alk/.adb or a project), named fields, no license. |
| `parts-diff` | 0 | parts | no | Compare the parts stored in a project with a parts database (missing, differing values). |
| `project-3d` | 0 | project | no | Offline 3D of a project: spaces, enclosures, device positions and boxes, drillings, routing segments, wire lengths. |
| `macro-export` | 0 | macro | yes | Export the 3D geometry of a macro to STL or OBJ (mm), or dump its BREP solids, for other CAD tools. |
| `project-search` | 0 | project | no | Search text in every table of a project offline (record, field, value, page, device). |
| `project-devices` | 0 | project | no | Device list offline: one row per device with tag, structure, parts, description, page, terminals. |
| `project-connections` | 0 | project | no | Connections offline: from/to device and pin, wire number, color, cross-section, length, cable, net. |
| `project-reports` | 0 | project | no | Evaluations offline: report pages by type, embedded form templates, generation dates. |
| `panel-spec` | 0 | panel | yes | Check a control panel layout (JSON eplan-panel/v1, mm) offline and draw its front view as SVG. |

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
- **Summary:** Draft, preview, or send redacted field feedback (dry-run unless --apply).
- **Usage:** `eplan feedback --note "TEXT" [--title "T"] [--kind K] [--contact EMAIL] [--apply] | eplan feedback --draft [--out FILE] [--max N] [--since ISO | --all] | eplan feedback --file FILE [--kind K] [--contact EMAIL] [--archive] [--apply]  (FILE also accepted as positional) | eplan feedback --history [--max N] | eplan feedback --reset-cursor`
- **Example:** `eplan feedback --draft`
- **Options:**
  - `--note` (`text`): Send or preview a quick inline.
  - `--title` (`t`): Short report title.
  - `--draft` (`flag`): Draft a redacted report from.
  - `--out` (`file`): Destination file for --draft.
  - `--since` (`iso`): Harvest telemetry strictly newer.
  - `--all` (`flag`): Ignore saved cursor and scan all.
  - `--file` (`file`): Markdown report file to preview.
  - `--kind` (`k`): Report kind: bug | gap | idea |.
  - `--contact` (`email`): Optional reply-to e-mail.
  - `--archive` (`flag`): Move the sent file to.
  - `--history` (`flag`): List locally recorded sent.
  - `--max` (`n`): Maximum items for --draft or.
  - `--reset-cursor` (`flag`): Delete .feedback-cursor.json so.
  - `--workspace` (`dir`): Override workspace directory for.

## `licenses`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Show license status and machine id; --activate performs the one-time online activation.
- **Usage:** `eplan licenses [--activate]`
- **Example:** `eplan licenses`
- **Options:**
  - `--activate` (`flag`): Activate this license online now.

## `daemon`

- **Ring:** 0 · **Family:** infra · **Writes:** no (read-only)
- **Summary:** Keep a warm process for repeated calls (status, start, stop); agents reach it through the codyte MCP server.
- **Usage:** `eplan daemon [status|start|stop] [--idle-sec N]`
- **Example:** `eplan daemon start --idle-sec 600`
- **Options:**
  - `--idle-sec` (`int`): With start: stop by itself after N seconds without calls (default 180).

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
  - `--file` (`path`): .elk, .edb or dir.
  - `--table` (`name`): Table or view: bom,cable (bare lists).
  - `--tables` (`flag`): List tables.
  - `--props` (`ids`): Property ids (csv).
  - `--fields` (`keys`): Row keys, e.g. id,dt,page.
  - `--summary` (`flag`): Counts only (no rows).
  - `--unplaced` (`flag`): Unplaced functions.
  - `--search` (`text`): Substring filter.
  - `--class` (`int`): Object class id.
  - `--lang` (`lang`): Default pt_BR.
  - `--max` (`int`): Default 20, max 200.
  - `--offset` (`int`): Skip N matches.
  - `--names` (`flag`): Property names.
  - `--raw-id` (`int`): Hex/ASCII dump + bags of one id.
  - `--csv` (`path`): CSV file.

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
- **Summary:** Inspect EPLAN PXF graphics (.ema/.ems/.emp macros, .f* forms, .fn1 plot frames, .fc2 contours): metadata, variants, layers, object counts; 3D box, mates, drillings.
- **Usage:** `eplan macro-inspect <file> [--details] [--all-mates]`
- **Example:** `eplan macro-inspect part.ema --details`
- **Options:**
  - `--file` (`path`): PXF file path (.ema/.ems/.emp/.f*/.fn1/.fc2).
  - `--details` (`flag`): Include per-variant connection points, placeholders, and P*/A* attributes.
  - `--all-mates` (`flag`): 3D macros: list every mate and drilling (default 12 and 20).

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
- **Summary:** Query local EPLAN API docs offline: signatures with return type and static, action parameters.
- **Usage:** `eplan api-catalog [--bin <dir>] [--source <stem|all>] [--search <term>] [--sig <Type|Member|Type.Member>] [--action <name>] [--max <N>]`
- **Example:** `eplan api-catalog --action DeviceList`
- **Options:**
  - `--bin` (`path`): EPLAN Bin directory with XML docs.
  - `--source` (`string`): XML stem (actions, heservices, datamodel, remoteclient, afu, ...) or all.
  - `--search` (`query`): Filter types/actions/methods.
  - `--sig` (`query`): Signatures by name: Type, Member or Type.Member.
  - `--action` (`name`): One action: docs and params (name, required, values).
  - `--max` (`int`): Max items returned (default: 30).

## `script-gen`

- **Ring:** 0 · **Family:** api · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Generate headless-safe EPLAN C# scripts or validate an existing .cs script offline (--check [--strict]).
- **Usage:** `eplan script-gen [--template <tpl>] [--name <Action>] [--project <elk>] [--param K=V]... [--out <file.cs>] [--check <file.cs>] [--bin <dir>] [--strict] [--apply]`
- **Example:** `eplan script-gen --template export-pdf --name ExportPdf --param EXPORTSCHEME=Default --out out.cs --apply`
- **Options:**
  - `--template` (`enum`): export-pdf|export-dxf|reports|check|backup|plc-export|parts-list|export-3d|model-view|custom.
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
  - `--op` (`op`): Operation; `--op list` (detail: --arg name=<op> or search=<term>).
  - `--project` (`path`): Project .elk (same as --arg project=).
  - `--arg` (`k=v`): Op param k=v (repeatable).
  - `--args` (`k=v;k=v`): Op params k=v;k2=v2.
  - `--mock` (`flag`): Mock host.

## `batch`

- **Ring:** 0 · **Family:** agent · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Run many verbs in one process (one bridge start); `$ref:ID.path` or `key=$ref:ID.path` passes a result on.
- **Usage:** `eplan batch (--script FILE | --inline 'a=verb args; verb $ref:a.path') [--check] [--fail-fast] [--digest] [--apply]`
- **Example:** `eplan batch --inline 'f=where sample --ext elk; project-info $ref:f.files.0.path' --digest`
- **Options:**
  - `--script` (`path`): JSON file {"items":[{"id","verb","args":[]}]}.
  - `--inline` (`text`): 'id=verb args; verb args' (ids default to s1, s2; single-quote in PowerShell).
  - `--check` (`flag`): Validate every step and run nothing.
  - `--fail-fast` (`flag`): Skip all steps after the first failure.
  - `--digest` (`flag`): Per step keep only ok, counts and scalar fields.

## `where`

- **Ring:** 0 · **Family:** agent · **Writes:** no (read-only)
- **Summary:** Find projects, macros, parts and archives by name in EPLAN data folders and the current directory.
- **Usage:** `eplan where <name> [--ext elk,ema] [--max 20] [--root DIR]`
- **Example:** `eplan where sample --ext elk`
- **Options:**
  - `--name` (`name`): Name, stem or part of it.
  - `--ext` (`csv`): Extensions, comma separated.
  - `--max` (`int`): Max files returned (default 20).
  - `--root` (`path`): Search only this directory (repeatable).

## `kb`

- **Ring:** 0 · **Family:** agent · **Writes:** no (read-only)
- **Summary:** Read the shipped docs by file, section or search term.
- **Usage:** `eplan kb [--list] [--file DOC] [--section HEADING] [--search TERM] [--max-bytes N]`
- **Example:** `eplan kb --file SKILL.md --section Rules`
- **Options:**
  - `--list` (`flag`): List docs, or the sections of --file.
  - `--file` (`doc`): Doc name, e.g. LIMITES.
  - `--section` (`text`): Heading (needs --file).
  - `--search` (`query`): Lines containing the term.
  - `--max-bytes` (`int`): Text cap (default 6000).

## `parts-read`

- **Ring:** 0 · **Family:** parts · **Writes:** no (read-only)
- **Summary:** Search and read parts master data offline (.alk/.adb or a project), named fields, no license.
- **Usage:** `eplan parts-read [--file <alk|adb|elk|edb>] [--search q] [--maker X] [--part NR] [--summary] [--all --detail --out-file f.json]`
- **Example:** `eplan parts-read --search contactor --max 10`
- **Options:**
  - `--file` (`path`): Default: installed DB.
  - `--kind` (`name`): parts, makers, drilling, ...
  - `--search` (`text`): Substring.
  - `--maker` (`text`): Short name.
  - `--type` (`int`): partType code.
  - `--group` (`int`): group code.
  - `--subgroup` (`int`): subGroup code.
  - `--missing` (`csv`): macro,dimensions,weight,...
  - `--fields` (`csv`): Columns (csv) or all.
  - `--part` (`name`): One record, full detail.
  - `--variant` (`name`): With --part.
  - `--summary` (`flag`): Counts only.
  - `--all` (`flag`): Every record.
  - `--detail` (`flag`): With --all: parts/v1.
  - `--max` (`int`): Default 20.
  - `--offset` (`int`): Skip N.
  - `--lang` (`lang`): Default en_US.

## `parts-diff`

- **Ring:** 0 · **Family:** parts · **Writes:** no (read-only)
- **Summary:** Compare the parts stored in a project with a parts database (missing, differing values).
- **Usage:** `eplan parts-diff <elk|edb> [--db <alk|adb>] [--fields a,b] [--max 20] [--offset N]`
- **Example:** `eplan parts-diff sample.elk --fields height,width,depth`
- **Options:**
  - `--file` (`path`): Project .elk or .edb.
  - `--db` (`path`): Default: installed DB.
  - `--fields` (`csv`): Compare only these (csv).
  - `--include-missing-project` (`flag`): List DB-only parts.
  - `--max` (`int`): Default 20.
  - `--offset` (`int`): Skip N.
  - `--lang` (`lang`): Default en_US.

## `project-3d`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Offline 3D of a project: spaces, enclosures, device positions and boxes, drillings, routing segments, wire lengths.
- **Usage:** `eplan project-3d <elk|edb|dir> [--tree] [--drillings] [--routing] [--dt tag] [--space loc] [--search q] [--fields k1,k2] [--max 20] [--offset 0] [--macros dir]`
- **Example:** `eplan project-3d sample.elk --space A1 --fields dt,part,position,box`
- **Options:**
  - `--file` (`path`): .elk file, .edb dir, or parent dir.
  - `--tree` (`flag`): Installation spaces, enclosures and their devices.
  - `--drillings` (`flag`): Drillings placed in the project.
  - `--routing` (`flag`): 3D routing segments and connection wire lengths.
  - `--dt` (`tag`): Device tag, full or without structure (e.g. +A1-FC1).
  - `--space` (`location`): Installation location (e.g. A1).
  - `--search` (`text`): Substring of tag, part number or macro.
  - `--fields` (`keys`): Row keys, e.g. dt,part,position,box.
  - `--max` (`int`): Rows per call (default 20, max 200).
  - `--offset` (`int`): Skip N rows (use nextOffset).
  - `--macros` (`path`): EPLAN Macros folder (default: beside the project, else installed).

## `macro-export`

- **Ring:** 0 · **Family:** macro · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Export the 3D geometry of a macro to STL or OBJ (mm), or dump its BREP solids, for other CAD tools.
- **Usage:** `eplan macro-export <file.ema> --out <file> [--format stl|obj|brep] [--frame device|page] [--variant id] [--apply] [--force]`
- **Example:** `eplan macro-export part_3D.ema --out part.stl --apply`
- **Options:**
  - `--file` (`path`): Macro file (.ema) with 3D geometry.
  - `--out` (`path`): Output file.
  - `--format` (`name`): stl (binary), obj or brep (default: from --out extension).
  - `--frame` (`name`): device (default) or page (macro drawing axes).
  - `--variant` (`id`): MacroVariant id (default: first with geometry).
  - `--force` (`flag`): Overwrite existing files.

## `project-search`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Search text in every table of a project offline (record, field, value, page, device).
- **Usage:** `eplan project-search <elk|edb> --search text [--table a,b] [--field 20011] [--exact] [--max 20]`
- **Example:** `eplan project-search sample.elk --search K1 --table Function,Connection`
- **Options:**
  - `--file` (`path`): .elk or .edb.
  - `--search` (`text`): Text to find.
  - `--table` (`csv`): Only these tables (csv).
  - `--field` (`name`): Property id, field key or name.
  - `--exact` (`flag`): Whole value only.
  - `--max` (`int`): Default 20, max 200.
  - `--offset` (`int`): Skip N.
  - `--lang` (`lang`): Default pt_BR.
  - `--csv` (`path`): CSV file.

## `project-devices`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Device list offline: one row per device with tag, structure, parts, description, page, terminals.
- **Usage:** `eplan project-devices <elk|edb> [--search q] [--location A1] [--plant X] [--code K] [--part nr] [--with-parts] [--csv f.csv]`
- **Example:** `eplan project-devices sample.elk --code XD --with-parts`
- **Options:**
  - `--file` (`path`): .elk or .edb.
  - `--search` (`text`): Tag, text or part.
  - `--plant` (`name`): Exact = identifier.
  - `--location` (`name`): Exact + identifier.
  - `--code` (`name`): Exact device code.
  - `--part` (`text`): Part number substring.
  - `--with-parts` (`flag`): Only devices with parts.
  - `--max` (`int`): Default 20, max 200.
  - `--offset` (`int`): Skip N.
  - `--lang` (`lang`): Default pt_BR.
  - `--csv` (`path`): CSV file.

## `project-connections`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Connections offline: from/to device and pin, wire number, color, cross-section, length, cable, net.
- **Usage:** `eplan project-connections <elk|edb> [--of -K1[:pin]] [--net name] [--cable W1] [--nets|--parts] [--csv f.csv]`
- **Example:** `eplan project-connections sample.elk --of -XD1:1`
- **Options:**
  - `--file` (`path`): .elk or .edb.
  - `--of` (`tag`): Device or device:pin.
  - `--net` (`name`): Potential name or value.
  - `--cable` (`tag`): Cable tag.
  - `--search` (`text`): Substring.
  - `--nets` (`flag`): One row per potential.
  - `--parts` (`flag`): One row per part: count, total length.
  - `--max` (`int`): Default 20, max 200.
  - `--offset` (`int`): Skip N.
  - `--csv` (`path`): CSV file.

## `project-reports`

- **Ring:** 0 · **Family:** project · **Writes:** no (read-only)
- **Summary:** Evaluations offline: report pages by type, embedded form templates, generation dates.
- **Usage:** `eplan project-reports <elk|edb> [--pages|--templates] [--type text] [--csv f.csv]`
- **Example:** `eplan project-reports sample.elk --pages --type terminal`
- **Options:**
  - `--file` (`path`): .elk or .edb.
  - `--pages` (`flag`): One row per report page.
  - `--templates` (`flag`): Embedded forms.
  - `--type` (`text`): Form or type substring.
  - `--max` (`int`): Default 20, max 200.
  - `--offset` (`int`): Skip N.
  - `--lang` (`lang`): Default pt_BR.
  - `--csv` (`path`): CSV file.

## `panel-spec`

- **Ring:** 0 · **Family:** panel · **Writes:** yes (dry-run default, `--apply` required)
- **Summary:** Check a control panel layout (JSON eplan-panel/v1, mm) offline and draw its front view as SVG.
- **Usage:** `eplan panel-spec <panel.json> [--db <alk>] [--preview --out <f.svg> [--apply] [--force]] [--max N] [--offset N] | --init [--out <f.json> [--apply]]`
- **Example:** `eplan panel-spec panel.json --preview --out panel.svg --apply`
- **Options:**
  - `--file` (`path`): Keys: cabinet, plate, rails, ducts, devices(tag, rail|x,y, size|macro|part), clearance.
  - `--init` (`flag`): Minimal valid spec; --out F --apply saves it.
  - `--preview` (`flag`): Front view SVG (needs --out).
  - `--out` (`path`): SVG (or --init JSON) file.
  - `--force` (`flag`): Overwrite --out.
  - `--db` (`path`): Parts database for device part sizes (default: installed).
  - `--max` (`int`): Devices and findings per call (default 12).
  - `--offset` (`int`): Skip N rows.

