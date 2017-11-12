# Especificação de Caso de Uso 

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 12/11/2017 | 0.1    | Especificação da UC39 | Bruno Matias Casas |

## UC35 - Fazer login com redes sociais

### Descrição:

Logar no 9gag utilizando registro em uma rede social.

### Atores:

* Usuário não logado

### Pré-condição:

* O usuário deve possuir um registro em uma rede social.

### Pós-Condição:

* O usuário perde acesso as funcionalidade que so podem ser acessadas após o login.
* O usuário é redirecionado para pagina de categoria "hot".

### Regras de Negócios

* [RN01]Logos das redes sociais como botões na pagina de login.
* [RN02]As redes sociais possíveis são: Facebook e google+. 
---

### Fluxo Principal:

1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica em alguma logo referente a uma rede social.[UC40 - Logar com o Facebook](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC40---logar-com-o-Facebook),[UC41 - Logar com o Google+](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC41---Logar-com-o-Google-)[FA02]
4. O sistema autentica os dados.[FA01]
5. O usuário agora logado, é redirecionado pra pagina de categoria "hot".

### Fluxos Alternativos

#### [FA01] O usuário nunca fez login no 9gag por redes sociais.
1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica em alguma logo referente a uma rede social.[UC40 - Logar com o Facebook](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC40---logar-com-o-Facebook),[UC41 - Logar com o Google+](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC41---Logar-com-o-Google-)[FA02]
4. O usuário não logado aceita termos de compartilhamento de informações.[FE01]
5. O usuário agora logado, é redirecionado pra pagina de categoria "hot".

#### [FA02] O usuário não possui sua conta de uma rede social salva em rede.
1. O usuário não logado acessa o sistema 9gag.
2. O usuário não logado clica em "Logar".
3. O usuário não logado clica na logo referente a uma rede social.
4. O usuário não logado preenche os campos de login da rede social.
5. O usuário clica em "logar".
6. O usuário retorna a parte 3 do fluxo principal ou do [FA01].


### Fluxo de Exceção

#### [FE01] Usuário recusa termos de compartilhamento de informações.
1. O sistema identifica a resposta feita pelo usuário, não permitindo.
2. O Sistema redireciona o usuário para a pagina de login.[UC02](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC02).
