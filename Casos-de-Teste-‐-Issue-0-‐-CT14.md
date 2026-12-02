**ID:** CT-14

**Título:** Atribuição automática de perfis após o cadastro

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.
- Ter acesso de consulta ao banco de dados ou à área de perfis do sistema.

**Dados:**

- Nome: José pernambuco
- CPF: 423.712.864-43
- E-mail: Jose@gmail.com
- Senha: 1234@Jpe
- Campus: Recife
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário realiza o cadastro com os dados válidos. | O cadastro é realizado com sucesso. |
| 2 | Consultar os perfis associados ao servidor cadastrado. | O servidor possui os perfis ROLE_COORDENADOR e ROLE_AVALIADOR. |
