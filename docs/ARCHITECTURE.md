<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L9      312B  Eplan-CLI Architecture -->
<!--   L13     982B  1. Two-Ring Split (`net8.0` vs `.NET Framework 4.8.1`) -->
<!--   L22     589B  2. Canonical Single-Registry Design -->
<!--   L30     704B  3. START Ecosystem Integration -->
<!-- ======================= END NAV INDEX ======================= -->

# Eplan-CLI Architecture

`Eplan-CLI` (`eplan`) follows the START engineering CLI architecture: deterministic JSON `v2` envelopes, strict dry-run safety, host-aware token budgets (`<= 9.5 KB` inline under Antigravity), and clean separation between offline Ring-0 analysis and future licensed Ring-1 automation.

## 1. Two-Ring Split (`net8.0` vs `.NET Framework 4.8.1`)

EPLAN Platform 2026 assemblies (`Eplan.EplApi.*u.dll`) target `.NET Framework 4.8.1` (x64) and require an active EPLAN license at runtime. To keep offline workflows instantaneous (`< 100 ms`), portable, and usable without an EPLAN license:

- **Ring 0 (`Eplan.Core` + `Eplan.Cli`, `net8.0`):** zero EPLAN assembly references; reads EPLAN files, archives, XML schemas, SQLite databases, and installed API XML documentation directly on disk.
- **Ring 1 (`Eplan.Bridge`, .NET Framework x64 worker; live operations not yet verified on a licensed EPLAN host):** dynamically locates `Platform\*\Bin\` via Windows Registry (`HKLM:\SOFTWARE\EPLAN\Eplan W3`) without committing any licensed DLL.
  - **Ring 1A:** gRPC `RemoteClient` + `CommandLineActions` + C# Scripting (works with standard Electric P8 / Pro Panel licenses).
  - **Ring 1B:** `EplApplication` / `DataModel` / Add-in bridge (requires EPLAN API Extension license).

## 2. Canonical Single-Registry Design

All verbs are registered in one canonical `VerbRegistry` table defining ring, family, write mode, options, PT/EN search keywords, usage, examples, and handlers. From that single source of truth, `eplan` drives:

- Command dispatch and strict option validation (`unknown-option`, `missing-option-value`, `needless-apply`, `reserved-device-name` for a path such as `NUL` or `CON`, all exit `2`).
- `eplan help --json`, `eplan help --search <query>`, `eplan help <verb> --schema` (`< 2 KB`).
- `eplan capabilities` and auto-generated `docs/VERBS.md`.

## 3. START Ecosystem Integration

- **Contract 1 (`io-manifest/v1`):** `eplan io-manifest` exports and cross-audits electrical I/O signals against `tia`, `codesys`, `cad`, `elipse`, and `proj` with deterministic issue codes (`MISSING_IN_CAD`, `MISSING_IN_PLC`, `ADDRESS_MISMATCH`, `DIRECTION_MISMATCH`).
- **Visual Preview Standard:** `eplan macro-preview` renders multi-view SVG (`operator`, `layers`, `bounds`, `wiring`) with single-target default `all`, batch default `operator`, `availableViews`, and contextual `hints`.
- **Cache & CI:** `index-sync` / `index-query` (SHA-256 cache), `snapshot` / `diff` (deterministic JSON without timestamps), `rules-check --strict`, and `export-doc` (Markdown).
