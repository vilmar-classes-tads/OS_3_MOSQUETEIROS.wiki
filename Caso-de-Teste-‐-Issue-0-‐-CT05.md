**ID:** CT-05

**Título:** Tentativa de cadastro de servidor sem E-mail

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Neymar Santos
- CPF: 122.234.456-78
- E-mail: (não informado)
- Senha: 5467@HhL
- Campus: Recife
- Área de Formação: Sistemas de Informação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo E-mail. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo E-mail é obrigatório e permanece na página de cadastro. |
