**ID:** CT-26

**Título:** Tentativa de cadastro de edital sem Fim da submissão

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir edital cadastrado com os dados de teste.

**Dados:**

- Título: Edital de Extensão 2026
- Número: 01
- Ano: 2026
- Início da submissão: 02/03/2026
- Fim da submissão: (não informado)
- Início da avaliação: 01/04/2026
- Fim da avaliação: 30/04/2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados do edital, exceto o campo Fim da submissão. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Fim da submissão é obrigatório e permanece na página de cadastro. |
