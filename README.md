# First Project - Claude Code + Git

Projeto inicial explorando o uso do **Claude Code** integrado com **Git** para desenvolvimento assistido por IA.

## Sobre

Este repositório foi criado como primeiro projeto utilizando o Claude Code CLI, ferramenta oficial da Anthropic para desenvolvimento de software com assistência de IA diretamente no terminal.

## Pré-requisitos

- [Node.js](https://nodejs.org/) (v18+)
- [Git](https://git-scm.com/)
- Claude Code CLI instalado:
  ```bash
  npm install -g @anthropic-ai/claude-code
  ```

## Como usar o Claude Code

### Iniciar uma sessão

```bash
claude
```

### Comandos úteis

| Comando | Descrição |
|---|---|
| `/help` | Lista todos os comandos disponíveis |
| `/config` | Abre as configurações |
| `/clear` | Limpa o contexto da conversa |
| `/init` | Gera um CLAUDE.md com documentação do projeto |
| `/code-review` | Revisão de código do diff atual |

### Fluxo com Git

```bash
# Faça suas alterações com ajuda do Claude Code
claude

# Verifique o status
git status

# Adicione e commite
git add .
git commit -m "feat: descrição da mudança"

# Envie para o repositório remoto
git push
```

## Recursos

- [Documentação do Claude Code](https://docs.anthropic.com/claude-code)
- [Claude Code no GitHub](https://github.com/anthropics/claude-code)
- [Reportar problemas](https://github.com/anthropics/claude-code/issues)

## Licença

MIT
