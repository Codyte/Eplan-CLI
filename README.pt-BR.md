# Eplan-CLI (`eplan`)

Automação por linha de comando para arquivos do **EPLAN Electric P8** e do **EPLAN Pro Panel**, com saída em JSON e simulação por padrão. Seu agente de IA lê projetos, gera a prévia de macros, audita listas de I/O do CLP e compara revisões.

> **Situação:** primeira versão (`v0.2.0`) em preparação. A página do produto e o instalador abrem junto com ela.

- **Página do produto:** [startautomation.com.br/eplan-cli/](https://startautomation.com.br/eplan-cli/) · [English](README.md)
- **Instalação rápida (PowerShell 7, sem administrador):**

```powershell
irm https://startautomation.com.br/eplan-cli/install.ps1 | iex
```

## O que cobre (30 comandos)

- Leitura offline de projetos (`.elk`, `.edb`, `.zw1`, `.zw9`), sem abrir o EPLAN e sem licença do EPLAN.
- Macros e páginas: inspeção e prévia em SVG (`.ema`, `.ems`, `.emp`).
- Peças e esquemas: pacotes `.edz`, XML de esquemas e dicionário de tradução.
- I/O do CLP: extrai a lista de I/O do projeto e compara com o lado do CLP.
- Qualidade: 17 regras de auditoria, comparação de revisões e relatório do projeto em Markdown.
- Sessão do EPLAN ao vivo: disponível pelo `eplan bridge`, ainda não verificada em estação com EPLAN licenciado.

Referência completa em [docs/VERBS.md](docs/VERBS.md).

## Requisitos

- Windows 10/11 x64 e PowerShell 7.
- EPLAN licenciado por você, só para os comandos ao vivo.
- Nada é gravado sem `--apply`.

## Ecossistema

Parte da lista [awesome-plc-skills](https://github.com/Codyte/awesome-plc-skills) — uma curadoria de skills para agentes de IA, CLIs determinísticas, pontes MCP e gateways de protocolo para engenharia de CLP, IHM e automação industrial.

## Licença

Software comercial proprietário da **START Automação Industrial Ltda**. Teste grátis de 14 dias. Veja [LICENSE](LICENSE) e a [EULA](https://startautomation.com.br/eplan-cli/eula).
