**ID:** CT-09

**Título:** Tentativa de cadastro de servidor sem Titulação

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Gabriel Portela
- CPF: 111.111.111-18
- E-mail: portelag@gmail.com
- Senha: 1234@Vsn
- Campus: Cabo
- Área de Formação: Ciência da Computação
- Titulação: (não informado)

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo Titulação. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Titulação é obrigatório e permanece na página de cadastro. |
