**ID:** CT-31

**Título:** Cadastro de edital com períodos de datas iguais

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir edital cadastrado com os dados de teste.

**Dados:**

- Título: Edital de Extensão 2026
- Número: 01
- Ano: 2026
- Início da submissão: 02/03/2026
- Fim da submissão: 02/03/2026
- Início da avaliação: 01/04/2026
- Fim da avaliação: 01/04/2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados do edital com data de início igual à de fim em cada período. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, realiza o cadastro, informa que "o edital foi cadastrado com sucesso" e exibe o edital na listagem. |

**Observações:**

- O resultado esperado considera que a regra de negócio admite períodos de um único dia. Caso não admita, o sistema deve rejeitar o cadastro e informar que o período é inválido.