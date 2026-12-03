**ID:** CT-37

**Título:** Cadastro de editais com números distintos

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado e na tela de cadastro de editais.
- Não possuir editais cadastrados com os dados de teste.

**Dados:**

- Edital A - Título: Edital de Extensão 2026; Número: 01; Ano: 2026
- Edital B - Título: Edital de Extensão 2026 (2ª chamada); Número: 02; Ano: 2026

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário cadastra o Edital A com datas válidas. | O edital é cadastrado com sucesso. |
| 2 | Usuário cadastra o Edital B com datas válidas. | O edital é cadastrado com sucesso. |
| 3 | Usuário acessa a listagem de editais. | Os dois editais são exibidos com seus respectivos números e anos. |