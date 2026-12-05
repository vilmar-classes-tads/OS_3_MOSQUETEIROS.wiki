**ID:** CT-13

**Título:** Armazenamento da senha em formato de hash

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário está na tela de cadastro de servidores.
- Não possuir servidor cadastrado com os dados de teste.
- Ter acesso de consulta ao banco de dados.

**Dados:**

- Nome: Pietro Oliveira
- CPF: 111.111.111-19
- E-mail: poliv@gmail.com
- Senha: 156@Iou
- Campus: Ipojuca
- Área de Formação: Ciência da Computação
- Titulação: Doutorado

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário realiza o cadastro com os dados válidos. | O cadastro é realizado com sucesso. |
| 2 | Consultar o registro do servidor no banco de dados. | O campo senha contém um hash e não o texto original "1234@Vsn". |