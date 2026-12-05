**ID:** CT-29

**Título:** Tentativa de cadastro de edital com início da submissão posterior ao fim

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir edital cadastrado com os dados de teste.

**Dados:**

- Título: Edital de Extensão 2026
- Número: 01
- Ano: 2026
- Início da submissão: 31/03/2026
- Fim da submissão: 02/03/2026
- Início da avaliação: 01/04/2026
- Fim da avaliação: 30/04/2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados do edital com o início da submissão posterior ao fim. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o período de submissão é inválido e permanece na página de cadastro. |
