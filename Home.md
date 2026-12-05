# 📚 OS 3 Mosqueteiros – Wiki

Bem-vindo(a) à wiki do projeto! Aqui ficam documentados os **casos de teste** de cada Issue, com a numeração dos CTs sequencial ao longo do projeto.

---

## 📊 Resumo

| Issue | Tema | Casos de Teste | Qtd. |
| :---: | ---- | :------------: | :--: |
| 0 | Cadastro de Usuários | CT-01 a CT-20 | 20 |
| 1 | Gerenciamento de Editais | CT-21 a CT-37 | 17 |
| | **Total** | | **37** |

---

## 🧪 Casos de Teste

<details open>
<summary><b>👤 Issue 0 – Cadastro de Usuários</b> (CT-01 a CT-20)</summary>

<br>

| ID | Título |
| :-: | ------ |
| [CT-01](Caso-de-Teste-‐-Issue-0-‐-CT01) | Tentativa de cadastro de servidor com dados válidos |
| [CT-02](Caso-de-Teste-‐-Issue-0-‐-CT02) | Tentativa de cadastro de servidor com campos opcionais preenchidos |
| [CT-03](Caso-de-Teste-‐-Issue-0-‐-CT03) | Tentativa de cadastro de servidor sem Nome |
| [CT-04](Caso-de-Teste-‐-Issue-0-‐-CT04) | Tentativa de cadastro de servidor sem CPF |
| [CT-05](Caso-de-Teste-‐-Issue-0-‐-CT05) | Tentativa de cadastro de servidor sem E-mail |
| [CT-06](Caso-de-Teste-‐-Issue-0-‐-CT06) | Tentativa de cadastro de servidor sem Senha |
| [CT-07](Caso-de-Teste-‐-Issue-0-‐-CT07) | Tentativa de cadastro de servidor sem Campus |
| [CT-08](Caso-de-Teste-‐-Issue-0-‐-CT08) | Tentativa de cadastro de servidor sem Área de Formação |
| [CT-09](Caso-de-Teste-‐-Issue-0-‐-CT09) | Tentativa de cadastro de servidor sem Titulação |
| [CT-10](Caso-de-Teste-‐-Issue-0-‐-CT10) | Tentativa de cadastro de servidor com CPF já cadastrado |
| [CT-11](Caso-de-Teste-‐-Issue-0-‐-CT11) | Tentativa de cadastro de servidor com e-mail já cadastrado |
| [CT-12](Caso-de-Teste-‐-Issue-0-‐-CT12) | Tentativa de cadastro de servidor com senha inferior a 6 caracteres |
| [CT-13](Caso-de-Teste-‐-Issue-0-‐-CT13) | Armazenamento da senha em formato de hash |
| [CT-14](Caso-de-Teste-‐-Issue-0-‐-CT14) | Atribuição automática de perfis após o cadastro |
| [CT-15](Caso-de-Teste-‐-Issue-0-‐-CT15) | Redirecionamento e mensagem de confirmação após o cadastro |
| [CT-16](Caso-de-Teste-‐-Issue-0-‐-CT16) | Manutenção dos dados preenchidos após erro de validação |
| [CT-17](Caso-de-Teste-‐-Issue-0-‐-CT17) | Cadastro de servidor com a opção de sexo "Outro" |
| [CT-18](Caso-de-Teste-‐-Issue-0-‐-CT18) | Tentativa de cadastro de servidor com CPF em formato inválido |
| [CT-19](Caso-de-Teste-‐-Issue-0-‐-CT19) | Tentativa de cadastro de servidor com e-mail em formato inválido |
| [CT-20](Caso-de-Teste-‐-Issue-0-‐-CT20) | Cadastro de servidor sem os campos opcionais |

</details>

<details open>
<summary><b>📄 Issue 1 – Gerenciamento de Editais</b> (CT-21 a CT-37)</summary>

<br>

| ID | Título |
| :-: | ------ |
| [CT-21](Caso-de-Teste-‐-Issue-1-‐-CT21) | Cadastro de edital com dados válidos |
| [CT-22](Caso-de-Teste-‐-Issue-1-‐-CT22) | Tentativa de cadastro de edital sem Título |
| [CT-23](Caso-de-Teste-‐-Issue-1-‐-CT23) | Tentativa de cadastro de edital sem Número |
| [CT-24](Caso-de-Teste-‐-Issue-1-‐-CT24) | Tentativa de cadastro de edital sem Ano |
| [CT-25](Caso-de-Teste-‐-Issue-1-‐-CT25) | Tentativa de cadastro de edital sem Início da submissão |
| [CT-26](Caso-de-Teste-‐-Issue-1-‐-CT26) | Tentativa de cadastro de edital sem Fim da submissão |
| [CT-27](Caso-de-Teste-‐-Issue-1-‐-CT27) | Tentativa de cadastro de edital sem Início da avaliação |
| [CT-28](Caso-de-Teste-‐-Issue-1-‐-CT28) | Tentativa de cadastro de edital sem Fim da avaliação |
| [CT-29](Caso-de-Teste-‐-Issue-1-‐-CT29) | Tentativa de cadastro de edital com início da submissão posterior ao fim |
| [CT-30](Caso-de-Teste-‐-Issue-1-‐-CT30) | Tentativa de cadastro de edital com início da avaliação posterior ao fim |
| [CT-31](Caso-de-Teste-‐-Issue-1-‐-CT31) | Cadastro de edital com períodos de datas iguais |
| [CT-32](Caso-de-Teste-‐-Issue-1-‐-CT32) | Listagem de editais cadastrados na área administrativa |
| [CT-33](Caso-de-Teste-‐-Issue-1-‐-CT33) | Listagem de editais sem editais cadastrados |
| [CT-34](Caso-de-Teste-‐-Issue-1-‐-CT34) | Edição de edital cadastrado |
| [CT-35](Caso-de-Teste-‐-Issue-1-‐-CT35) | Tentativa de edição de edital com período inválido |
| [CT-36](Caso-de-Teste-‐-Issue-1-‐-CT36) | Persistência das alterações de edital |
| [CT-37](Caso-de-Teste-‐-Issue-1-‐-CT37) | Cadastro de editais com números distintos |

</details>

---

<sub>💡 Use a barra lateral para navegar direto até qualquer caso de teste.</sub>