**ID:** CT-10

**Título:** Tentativa de cadastro de servidor com CPF já cadastrado

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Existir servidor cadastrado com o CPF 111.111.111-11 e o e-mail vilmar@gmail.com.

**Dados:**

- Nome: Maria Souza
- CPF: 111.111.111-11
- E-mail: maria@gmail.com
- Senha: 1234@Vsn
- Campus: Recife
- Área de Formação: Engenharia de Software
- Titulação: Mestrado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios com um CPF já cadastrado. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o CPF já está cadastrado e permanece na página de cadastro. |
