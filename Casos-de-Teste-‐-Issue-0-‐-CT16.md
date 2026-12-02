**ID:** CT-16

**Título:** Manutenção dos dados preenchidos após erro de validação

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.

**Dados:**

- Nome: Vilmar Nepomuceno
- CPF: 111.111.111-12
- E-mail: vilmar@gmail.com
- Senha: 1234@Vsn
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário preenche os dados obrigatórios com um CPF inválido. | Os dados são preenchidos. |
| 2 | O usuário clica no botão cadastrar | O sistema valida as informações, não realiza o cadastro, informa que o CPF é inválido e permanece na página de cadastro. |
| 3 | Observar o formulário após o retorno. | Os campos preenchidos permanecem com os valores informados. |
