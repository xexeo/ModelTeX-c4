# ModelTeX-c4

**C4 software architecture diagrams for LaTeX / TikZ** — part of the [ModelTeX](https://xexeo.github.io/ModelTeX/) family, built natively on the OMG Diagram Definition 1.1 (`modeltex-base`) core.

- **Web page:** https://xexeo.github.io/ModelTeX-c4/
- **Portuguese page:** https://xexeo.github.io/ModelTeX-c4/pt/
- **Manual (PDF):** https://xexeo.github.io/ModelTeX-c4/manual.pdf
- **Version:** `0.1.0`

## Features

- **All C4 abstraction levels & views:** System Context, Container (with database cylinders via `db`), Component, Dynamic (`step=<n>`), and Deployment (`\DeploymentNode`) diagrams.
- **Idiomatic commands:** `\Person`, `\SoftwareSystem`, `\Container`, `\Component`, `\Boundary`, `\DeploymentNode`, `\Rel`, `\BiRel`.
- **Internal & external distinction:** Official C4 blue hierarchy for internal elements and grey styling via `external`.
- **OMG DD 1.1 guarantees:** Node ID uniqueness, boundary member validation, and relationship endpoint checks via `modeltex-base`.
- **Global & local restyling + monochrome:** Full support for `\ModelTeXSetStyle`, local `color=` / TikZ options, and pure black-and-white `[monochrome]` output.
- **Dual-engine verified:** Tested on both `pdfLaTeX` and `LuaLaTeX`.

## Quick Start

```latex
\usepackage{modeltex-c4}

\begin{c4diagram}
  \Person[at={(0,3.8)}]{user}{Customer}{A bank customer.}
  \SoftwareSystem[at={(0,0)}]{bank}{Internet Banking}{Manages accounts and payments.}
  \SoftwareSystem[at={(7.0,0)},external]{mail}{E-mail System}{External SMTP service.}
  \Rel{user}{bank}{Views balances}{HTTPS}
  \Rel{bank}{mail}{Sends notifications}{SMTP}
\end{c4diagram}
```

## Build from Source

```bash
latex modeltex-c4.ins        # extracts modeltex-c4.sty and modeltex-c4-tests.tex
pdflatex modeltex-c4.dtx     # compiles the manual
pdflatex modeltex-c4-tests.tex
lualatex modeltex-c4-tests.tex
```

## Author & License

Geraldo Xexéo — Programa de Engenharia de Sistemas e Computação, COPPE, Universidade Federal do Rio de Janeiro.
Licensed under LPPL 1.3c or later.
