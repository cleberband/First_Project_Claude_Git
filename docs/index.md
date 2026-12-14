# First Project - Claude Code + Git

Repositório de aprendizado para explorar o desenvolvimento assistido por IA com o **Claude Code** integrado ao fluxo de trabalho com **Git** e **GitHub**.

## Tipo de projeto

Projeto **de estudo / sandbox**. O objetivo é praticar o ciclo completo de desenvolvimento com o Claude Code: criar arquivos, fazer commits, abrir branches e Pull Requests e enviar alterações ao GitHub.

O repositório já está preparado (via `.gitignore`) para evoluir para uma **API em Python com FastAPI**, mas **ainda não contém código-fonte** da aplicação.

## Status atual

| Item | Situação |
|---|---|
| Documentação (README) | ✅ Criada |
| `.gitignore` para Python/FastAPI | ✅ Adicionado |
| Site de documentação (GitHub Pages + MkDocs) | ✅ Configurado |
| Atualização automática da documentação | ✅ Configurada (ver [Documentação automática](documentacao-automatica.md)) |
| Código da API (FastAPI) | ⏳ Ainda não iniciado |
| Testes automatizados | ⏳ Ainda não iniciados |

## Tecnologias

### Em uso

- **[Claude Code](https://docs.anthropic.com/claude-code)**: assistente de IA da Anthropic para desenvolvimento
- **[Git](https://git-scm.com/)**: controle de versão
- **[GitHub](https://github.com/)**: hospedagem, Pull Requests, Actions e Pages
- **[MkDocs Material](https://squidfunk.github.io/mkdocs-material/)**: gerador deste site

### Planejadas

- **Python** + **FastAPI** + **Uvicorn**
- **pytest**, **Ruff**, **mypy**
- **Alembic** + **SQLite**
- **Docker**

## Estrutura do repositório

```
.
├── .github/
│   ├── docs-rules.md              # Regras que o Claude segue ao atualizar a documentação
│   └── workflows/
│       ├── docs-check.yml         # Propõe atualização da documentação em PRs
│       └── deploy-pages.yml       # Publica o site no GitHub Pages
├── docs/                          # Fonte deste site (Markdown)
├── mkdocs.yml                     # Configuração do MkDocs
├── requirements-docs.txt          # Dependências para gerar o site
├── .gitignore
└── README.md
```
