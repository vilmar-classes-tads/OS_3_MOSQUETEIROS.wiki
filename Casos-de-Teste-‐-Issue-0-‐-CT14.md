**ID:** CT-14

**Título:** Atribuição automática de perfis após o cadastro

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.
- Ter acesso de consulta ao banco de dados ou à área de perfis do sistema.

**Dados:**

- Nome: Vilmar Nepomuceno
- CPF: 111.111.111-11
- E-mail: vilmar@gmail.com
- Senha: 1234@Vsn
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário realiza o cadastro com os dados válidos. | O cadastro é realizado com sucesso. |
| 2 | Consultar os perfis associados ao servidor cadastrado. | O servidor possui os perfis ROLE_COORDENADOR e ROLE_AVALIADOR. |
