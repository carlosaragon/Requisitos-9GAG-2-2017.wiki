# Especificação de Caso de Uso

### Histórico da Revisão

|    Data    | Versão |                    Descrição                    |              Autor             |
|:----------:|:------:|:-----------------------------------------------:|:------------------------------:|
| 19/09/2017 | 0.1    | Descrição, Atores, Pré-Condição e Pós-Condição. | Iasmin Mendes                 |

## UC04 - Criar Post

### Descrição:

Criação de uma postagem apartir de uma imagem ou vídeo, que será publicada no site.

### Atores:

* Usuário logado

### Pre-condição:

* O usuário deve estar logado.

### Pós-Condição:

* O post é publicado e deve ser exibido na categoria Fresh

### Regras de Negócio

* [RN01] O campo Nome Completo deve ter somente letras.

#### Exclusão:

* [RN02] O Assistente Administrativo só poderá excluir sua conta se houver pelo menos mais um Assistente Administrativo cadastrado no sistema.

### Fluxo Principal:

#### Alteração
1. O usuário acessa o sistema.
2. O usuário clica em "Minha Conta".
3. O sistema solicita ao usuário o preenchimento dos campos.
4. O usuário altera os dados [RN01].
5. O usuário clica em "Salvar".
6. O sistema irá validar os campos do formulário [FA01] [FA02].
7. O sistema salva as alterações no usuário.
8. O sistema redireciona o usuário para a página de usuário.
9. O caso de uso é encerrado.

#### Visualização
1. O usuário acessa o sistema.
2. O usuário clica em "Minha Conta".
3. O usuário visualiza seus dados.
4. O caso de uso é encerrado.


#### Exclusão
1. O usuário acessa o sistema.
2. O usuário clica em "Minha Conta".
3. O usuário clica em "Excluir Conta".
4. O sistema mostra uma mensagem de confirmação [M2].
5. O usuário clica em Confirmar.
6. O sistema irá validar a [RN02] [FA01].
7. O sistema exclui o usuário.
8. O sistema retorna para a página inicial com [M4].
9. O caso de uso é encerrado.

### Fluxos Alternativo

#### [FA01] Usuário não preenche algum campo
1. O sistema irá detectar que os campos não estão preenchidos.
2. O sistema retorna para o passo 2 do fluxo principal com [M1].

#### [FA02] Usuário preenche algum campo incorretamente
1. O sistema irá detectar que os campos foram preenchidos de forma incorretamente.
2. O sistema retorna para o passo 2 do fluxo principal com [M1].

#### [FA01] O Assistente Administrativo tenta excluir a si mesmo, sendo a única conta do tipo Assistente Administrativo
1. O sistema detecta que há somente uma conta do tipo Assistente Administrativo no banco de dados.
2. O sistema retorna para o passo 2 do fluxo principal com [M3].

### Mensagens
* [M1] Os campos <nomes de cada campo> foram preenchidos de forma incorreta.
* [M2] Tem Certeza que Deseja Excluir ?
* [M3] Não é possível excluir o único Assistente Administrativo.
* [M4] Usuário excluido com sucesso.

