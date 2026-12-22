# Eplan-CLI (`eplan`)

Command-line automation for **EPLAN Electric P8** and **EPLAN Pro Panel** files, with structured JSON output and a preview by default. Your AI agent reads projects, previews macros, audits PLC I/O lists and compares revisions.

> **Status:** first release (`v0.2.0`) in preparation. The product page and the installer open with it.

- **Product page:** [startautomation.com.br/en/eplan-cli/](https://startautomation.com.br/en/eplan-cli/) · [Português](README.pt-BR.md)
- **Quick install (PowerShell 7, no administrator rights):**

```powershell
irm https://startautomation.com.br/eplan-cli/install.ps1 | iex
```

## What it covers (30 commands)

- Offline project reading (`.elk`, `.edb`, `.zw1`, `.zw9`), without opening EPLAN and without an EPLAN license.
- Macros and pages: inspection and SVG preview (`.ema`, `.ems`, `.emp`).
- Parts and schemes: `.edz` packages, scheme XML and the translation dictionary.
- PLC I/O: extracts the I/O list from the project and compares it with the PLC side.
- Quality: 17 audit rules, revision comparison and a Markdown project report.
- Live EPLAN session: available through `eplan bridge`, not yet verified on a licensed EPLAN host.

See [docs/VERBS.md](docs/VERBS.md) for the complete command reference.

## Requirements

- Windows 10/11 x64 and PowerShell 7.
- Your own licensed EPLAN for live commands only.
- Nothing is written without `--apply`.

## Ecosystem

Part of [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — a curated list of AI agent skills, deterministic CLIs, MCP bridges, and protocol gateways for PLC, HMI, and industrial automation engineering.

## License

Proprietary commercial software by **START Automação Industrial Ltda**. 14-day free trial. See [LICENSE](LICENSE) and the [EULA](https://startautomation.com.br/eplan-cli/eula).
