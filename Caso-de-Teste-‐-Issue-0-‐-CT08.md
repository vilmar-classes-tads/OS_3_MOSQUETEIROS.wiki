**ID:** CT-08

**Título:** Tentativa de cadastro de servidor sem Área de Formação

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Vivian Santos
- CPF: 111.111.111-11
- E-mail: vivi@gmail.com
- Senha: vivi123@V
- Campus: Paulista
- Área de Formação: (não informado)
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo Área de Formação. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Área de Formação é obrigatório e permanece na página de cadastro. |
