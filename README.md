# First Project - Claude Code + Git

Repositório de aprendizado para explorar o desenvolvimento assistido por IA com o **Claude Code** integrado ao fluxo de trabalho com **Git** e **GitHub**.

📖 **Documentação completa:** <https://cleberband.github.io/First_Project_Claude_Git/> (gerada a partir da pasta `docs/` com MkDocs e atualizada automaticamente a cada PR com alteração de código; veja `docs/documentacao-automatica.md`).

## Tipo de projeto

Projeto **de estudo / sandbox**. O objetivo é praticar o ciclo completo de desenvolvimento usando o Claude Code: criar arquivos, fazer commits, abrir branches e Pull Requests e enviar alterações ao GitHub.

O repositório já está preparado (via `.gitignore`) para evoluir para uma **API em Python com FastAPI**, mas **ainda não contém código-fonte** da aplicação.

## Status atual

| Item | Situação |
|---|---|
| Documentação (README) | ✅ Criada |
| `.gitignore` para Python/FastAPI | ✅ Adicionado (PR #1) |
| Validação de push pelo Claude Code | ✅ Concluída (`teste_envio.txt`) |
| Código da API (FastAPI) | ⏳ Ainda não iniciado |
| Testes automatizados | ⏳ Ainda não iniciados |

## Tecnologias

### Em uso
- **[Claude Code](https://docs.anthropic.com/claude-code)** — assistente de IA da Anthropic para desenvolvimento no terminal / app desktop
- **[Git](https://git-scm.com/)** — controle de versão
- **[GitHub](https://github.com/)** — hospedagem do repositório, Pull Requests

### Planejadas (conforme `.gitignore`)
- **Python** com ambiente virtual (`venv`)
- **FastAPI** + **Uvicorn** — framework web e servidor ASGI
- **pytest** — testes
- **Ruff** / **mypy** — lint e checagem de tipos
- **Alembic** — migrações de banco de dados
- **SQLite** — banco de dados local
- **Docker** — containerização

## Estrutura do repositório

```
.
├── .gitignore        # Regras de ignore para Python, FastAPI, IDEs, Docker e bancos locais
├── README.md         # Este arquivo
└── teste_envio.txt   # Arquivo de teste usado para validar o push ao GitHub
```

## Pré-requisitos

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (v18+) — para instalar o Claude Code CLI
- Claude Code CLI:
  ```bash
  npm install -g @anthropic-ai/claude-code
  ```
- (Futuro) [Python](https://www.python.org/) 3.10+

## Como começar

```bash
git clone https://github.com/cleberband/First_Project_Claude_Git.git
cd First_Project_Claude_Git
claude
```

### Comandos úteis do Claude Code

| Comando | Descrição |
|---|---|
| `/help` | Lista todos os comandos disponíveis |
| `/clear` | Limpa o contexto da conversa |
| `/init` | Gera um `CLAUDE.md` com documentação do projeto |
| `/code-review` | Revisão de código do diff atual |

## Fluxo de trabalho com Git

O projeto segue o padrão de **branch + Pull Request** e mensagens no formato [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:` ...).

```bash
# Crie uma branch para a mudança
git checkout -b feat/minha-mudanca

# Faça as alterações com ajuda do Claude Code
claude

# Revise, adicione e commite
git status
git add .
git commit -m "feat: descrição da mudança"

# Envie e abra um Pull Request
git push -u origin feat/minha-mudanca
```

## Próximos passos

- [ ] Criar a estrutura inicial da API FastAPI (`app/main.py`)
- [ ] Adicionar `requirements.txt` ou `pyproject.toml`
- [ ] Configurar testes com pytest
- [ ] Gerar um `CLAUDE.md` com `/init`

## Recursos

- [Documentação do Claude Code](https://docs.anthropic.com/claude-code)
- [Claude Code no GitHub](https://github.com/anthropics/claude-code)
- [Documentação do FastAPI](https://fastapi.tiangolo.com/)

## Licença

MIT
