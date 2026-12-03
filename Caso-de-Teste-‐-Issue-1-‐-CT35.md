**ID:** CT-35

**Título:** Tentativa de edição de edital com período inválido

**Pré-condições:**

- O sistema deve estar acessível.
- O usuário administrador está autenticado.
- Existir ao menos um edital cadastrado (Edital de Extensão 2026, número 01, ano 2026).

**Dados:**

- Fim da submissão: 01/03/2026 (anterior ao início, 02/03/2026)

| Passo | Ação/Passos | Resultado Esperado |
| ----- | ----------- | ------------------ |
| 1 | Usuário seleciona o edital na listagem e aciona a edição. | O formulário é exibido com os dados atuais do edital. |
| 2 | Usuário altera o fim da submissão para data anterior ao início e clica no botão salvar. | O sistema não salva as alterações, informa que o período de submissão é inválido e permanece na página de edição. 