**ID:** CT-24

**Título:** Tentativa de cadastro de edital sem Ano

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir edital cadastrado com os dados de teste.

**Dados:**

- Título: Edital de Extensão 2026
- Número: 01
- Ano: (não informado)
- Início da submissão: 02/03/2026
- Fim da submissão: 31/03/2026
- Início da avaliação: 01/04/2026
- Fim da avaliação: 30/04/2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados do edital, exceto o campo Ano. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Ano é obrigatório e permanece na página de cadastro. |
