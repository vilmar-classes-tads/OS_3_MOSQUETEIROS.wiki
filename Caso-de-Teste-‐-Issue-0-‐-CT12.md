**ID:** CT-12

**Título:** Tentativa de cadastro de servidor com senha inferior a 6 caracteres

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Giulia Gomes
- CPF: 111.111.821-11
- E-mail: giulia@gmail.com
- Senha: 12@Fr
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios com uma senha de 5 caracteres. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que a senha deve ter no mínimo 6 caracteres e permanece na página de cadastro. |a