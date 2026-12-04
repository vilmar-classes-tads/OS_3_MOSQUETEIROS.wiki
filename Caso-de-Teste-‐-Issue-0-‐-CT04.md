**ID:** CT-04

**Título:** Tentativa de cadastro de servidor sem CPF

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Fábio Assis
- CPF: (não informado)
- E-mail: fbio@gmail.com
- Senha: 1234456@Ll@
- Campus: Recife
- Área de Formação: Engenharia da Computação
- Titulação: Mestrado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios, exceto o campo CPF. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o campo CPF é obrigatório e permanece na página de cadastro. |
