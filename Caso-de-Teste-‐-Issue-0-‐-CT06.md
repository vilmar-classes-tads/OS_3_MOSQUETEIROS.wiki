**ID:** CT-06

**Título:** Tentativa de cadastro de servidor sem Senha

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Caio Douglas
- CPF: 777.777.777-77
- E-mail: cd@gmail.com
- Senha: (não informado)
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo Senha. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Senha é obrigatório e permanece na página de cadastro. |
