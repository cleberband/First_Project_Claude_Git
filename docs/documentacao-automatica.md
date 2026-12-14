# Documentação automática

Este site é mantido atualizado por uma automação que **propõe** mudanças. Nada é publicado sem a sua revisão.

## Como funciona

```
PR com alteração de código aberto/atualizado para a main
        │
        ▼
Workflow "Docs check" (.github/workflows/docs-check.yml)
  1. lista os arquivos alterados no PR
  2. se nenhum arquivo de código mudou → encerra sem custo
  3. se mudou código → o Claude lê o diff e a pasta docs/
     e decide se a documentação precisa mudar
  4. se mudou algo em docs/ → abre um PR "docs: atualização automática"
     apontando para o branch do seu PR
        │
        ▼
Você revisa o PR de documentação → aprova → merge no seu branch
        │
        ▼
Seu PR (código + docs) é mergeado na main
        │
        ▼
Workflow "Deploy GitHub Pages" (.github/workflows/deploy-pages.yml)
publica o site atualizado
```

## O que conta como "alteração de código"

Qualquer arquivo alterado **fora** destes caminhos:

- `docs/`
- arquivos `*.md`
- `mkdocs.yml` e `requirements-docs.txt`
- `.github/`
- `.gitignore`

## Regras seguidas pelo Claude

As instruções ficam em [`.github/docs-rules.md`](https://github.com/cleberband/First_Project_Claude_Git/blob/main/.github/docs-rules.md). Edite esse arquivo para mudar o tom, as páginas acompanhadas ou o que deve ser documentado.

## Configuração necessária (uma vez)

1. **Chave da API da Anthropic**: em *Settings → Secrets and variables → Actions*, crie o secret `ANTHROPIC_API_KEY`.
2. **Permissão para o Actions abrir PRs**: em *Settings → Actions → General → Workflow permissions*, marque *Allow GitHub Actions to create and approve pull requests*.
3. **GitHub Pages**: em *Settings → Pages → Build and deployment → Source*, escolha **GitHub Actions**.

!!! note "Limitações"
    - PRs abertos a partir de forks não recebem a sugestão, porque os secrets não ficam disponíveis para eles.
    - O PR de documentação é aberto com o `GITHUB_TOKEN`, então ele não dispara outros workflows. Isso é intencional e evita loops.
