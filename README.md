# Eplan-CLI (`eplan`)

Command-line interface for **EPLAN Electric P8** and **EPLAN Pro Panel** with deterministic JSON `v2` output, dry-run safety (`--apply` explicit), and `<= 9.5 KB` token-safe inline envelopes.

## Quick Start

```powershell
eplan diag --brief
eplan help --search "<intent>"
eplan help <verb> --schema
```

## Licence

The commercial build needs `eplan.lic`; check it with `eplan licenses` (status and machine id) and activate with `eplan licenses --activate`. `help`, `version`, `env`, `diag`, `doctor`, `daemon` and `licenses` run without one. See [INSTALL.md](INSTALL.md).

## Documentation

- [SKILL.md](SKILL.md) — Agent boot and discovery map
- [AGENTS.md](AGENTS.md) — Operating manual and invariants
- [docs/VERBS.md](docs/VERBS.md) — Auto-generated verb reference
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Two-ring architecture and START ecosystem contracts
- [docs/LIMITES.md](docs/LIMITES.md) — Verified format and license boundaries
