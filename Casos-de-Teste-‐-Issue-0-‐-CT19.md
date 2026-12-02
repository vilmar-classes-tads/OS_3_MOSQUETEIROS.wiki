**ID:** CT-19

**Título:** Tentativa de cadastro de servidor com e-mail em formato inválido

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Vilmar Nepomuceno
- CPF: 111.111.111-11
- E-mail: vilmar.gmail.com
- E-mail (variação 2): vilmar@
- Senha: 1234@Vsn
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios com e-mail sem o caractere "@" (vilmar.gmail.com). | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o e-mail é inválido e permanece na página de cadastro. |
| 3 | Usuário substitui o e-mail por um sem domínio (vilmar@). | O campo é atualizado. |
| 4 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o e-mail é inválido e permanece na página de cadastro. |
