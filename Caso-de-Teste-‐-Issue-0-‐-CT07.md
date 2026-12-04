**ID:** CT-07

**Título:** Tentativa de cadastro de servidor sem Campus

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Leonardo Souza
- CPF: 222.222.222-11
- E-mail: leo129@gmail.com
- Senha: 12345@Gvn
- Campus: (não informado)
- Área de Formação: Ciência da Computação
- Titulação: Mestrado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo Campus. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo Campus é obrigatório e permanece na página de cadastro. |
