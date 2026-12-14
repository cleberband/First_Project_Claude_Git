# Fluxo de trabalho

O projeto segue o padrão **branch + Pull Request** com mensagens no formato [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:` ...).

```bash
# Crie uma branch para a mudança
git checkout -b feat/minha-mudanca

# Faça as alterações com ajuda do Claude Code
claude

# Revise, adicione e commite
git status
git add .
git commit -m "feat: descrição da mudança"

# Envie e abra um Pull Request para a main
git push -u origin feat/minha-mudanca
```

Ao abrir o Pull Request, a verificação automática de documentação entra em ação. Veja [Documentação automática](documentacao-automatica.md).

## Próximos passos do projeto

- [ ] Criar a estrutura inicial da API FastAPI (`app/main.py`)
- [ ] Adicionar `requirements.txt` ou `pyproject.toml`
- [ ] Configurar testes com pytest
- [ ] Gerar um `CLAUDE.md` com `/init`
