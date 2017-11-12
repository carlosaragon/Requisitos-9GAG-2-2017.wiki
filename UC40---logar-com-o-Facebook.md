# Especificação de Caso de Uso 

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 05/11/2017 | 0.1    | Especificação da UC40 | Bruno Matias Casas |

## UC35 - logar com o Facebook.

### Descrição:

Logar no 9gag utilizando registro do facebook.

### Atores:

* Usuário não logado

### Pré-condição:

* O usuário deve possuir um registro na rede social Facebook.

### Pós-Condição:

* O usuário perde acesso as funcionalidade que so podem ser acessadas após o login.
* O usuário é redirecionado para pagina de categoria "hot".

### Regras de Negócios

* [RN01]Logos da rede social Facebook como botão na pagina de login.
---

### Fluxo Principal:

1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica na logo referente ao Facebook.[FA02]
4. O sistema autentica os dados.[FA01]
5. O usuário agora logado, é redirecionado pra pagina de categoria "hot".

### Fluxos Alternativos

#### [FA01] O usuário nunca fez login no 9gag pelo Facebook.
1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica na logo referente ao Facebook.[FA02]
4. O usuário não logado aceita termos de compartilhamento de informações.[FE01]
5. O usuário agora logado, é redirecionado pra pagina de categoria "hot".

#### [FA02] O usuário não possui sua conta do Facebook salva em rede.
1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica na logo referente ao Facebook.
4. O usuário não logado preenche os campos de login do Facebook.
5. O usuário clica em "logar".
6. O usuário retorna a parte 3 do fluxo principal ou do [FA01].

### Fluxo de Exceção

#### [FE01] Usuário recusa termos de compartilhamento de informações.
1. O sistema identifica a resposta feita pelo usuário, não permitindo.
2. O Sistema redireciona o usuário para a pagina de login.[UC02](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC02).
