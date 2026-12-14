# Regras para a atualização automática da documentação

Você está revisando um Pull Request deste repositório para decidir se a documentação em `docs/` precisa mudar.

## Quando atualizar

Atualize a documentação somente se a alteração de código mudar algo que um leitor do site precisa saber:

- novos endpoints, comandos, parâmetros, variáveis de ambiente ou arquivos de configuração
- comportamento que mudou ou foi removido
- novos passos de instalação, execução ou dependências
- mudança na estrutura de pastas descrita em `docs/index.md`
- itens de "Status atual" e "Próximos passos" que passaram a estar concluídos

Não atualize por refatorações internas, renomeação de variáveis locais, testes ou ajustes de estilo.

## Como escrever

- Português do Brasil, tom direto e objetivo.
- Edite as páginas existentes antes de criar novas. Se criar uma página, adicione-a ao `nav` em `mkdocs.yml`.
- Não invente funcionalidades: documente apenas o que está no código.
- Mantenha exemplos de código executáveis e coerentes com o código do PR.
- Não altere arquivos fora de `docs/` e `mkdocs.yml`.
