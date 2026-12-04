**ID:** CT-03

**Título:** Tentativa de cadastro de servidor sem Nome

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: (não informado)
- CPF: 111.111.111-11
- E-mail: maicon@gmail.com
- Senha: 1234@cPa
- Campus: Recife
- Área de Formação: Engenharia Elétrica
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo Nome. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Nome é obrigatório e permanece na página de cadastro. |
