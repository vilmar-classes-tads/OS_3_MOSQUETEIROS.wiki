**ID:** CT-21

**Título:** Cadastro de edital com dados válidos

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir edital cadastrado com os dados de teste.

**Dados:**

- Título: Edital de Extensão 2026
- Número: 01
- Ano: 2026
- Início da submissão: 02/03/2026
- Fim da submissão: 31/03/2026
- Início da avaliação: 01/04/2026
- Fim da avaliação: 30/04/2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche todos os campos do edital. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, realiza o cadastro, informa que "o edital foi cadastrado com sucesso" e exibe o edital na listagem. |
