# Primeiros passos

## Pré-requisitos

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (v18+), para instalar o Claude Code CLI
- Claude Code CLI:

    ```bash
    npm install -g @anthropic-ai/claude-code
    ```

- [Python](https://www.python.org/) 3.10+ (para gerar o site de documentação localmente e, no futuro, para a API)

## Clonar e abrir o projeto

```bash
git clone https://github.com/cleberband/First_Project_Claude_Git.git
cd First_Project_Claude_Git
claude
```

## Visualizar a documentação localmente

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

Abra <http://127.0.0.1:8000> no navegador. O site recarrega sozinho a cada alteração em `docs/`.

## Comandos úteis do Claude Code

| Comando | Descrição |
|---|---|
| `/help` | Lista todos os comandos disponíveis |
| `/clear` | Limpa o contexto da conversa |
| `/init` | Gera um `CLAUDE.md` com documentação do projeto |
| `/code-review` | Revisão de código do diff atual |
