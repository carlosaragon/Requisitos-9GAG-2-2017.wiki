# Brainstorming

## Histórico de Revisão

| Data | Responsável |Versão | Mudança realizada |
|---|---|---|---|
|**01/09/17**|  Ateldy Brasil, Bruno Matias, Carlos Aragon, Daniel Marques, Wallacy Braz e Iasmin Mendes | 0.1  | Relato do Processo de Observação|
|**12/11/17**|  Carlos Aragon | 0.2  | Links site 9gag para documento de observação |
|**12/11/17**|  Carlos Aragon | 1.0  | Revisão |
|**13/11/17**|  Ateldy Brasil | 1.1  | Revisão |
---

## Resultados da Observação Participativa

#### Cadastro 
O usuário ao acessar o site clicou na opção de cadastrar, e teve as opções de se cadastrar utilizando o e-mail, o Facebook ou sua conta do Google. No caso de se cadastrar com uma conta externa ao 9Gag, o usuário precisou inserir confirmar as permissões de acesso do sistema 9gag a conta antes de finalizar o cadastrato. [Referência 1](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Cadastrar_Usu%C3%A1rio_Email.png) [Referência 2](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Cadastrar.png)

#### Login
O usuário ao acessar o site clicou na opção de fazer login, e teve as opções de entrar utilizando o e-mail, o Facebook ou sua conta do Google. Após fazer login o usuário foi redirecionado para a página principal do site. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Login.png)

#### Criar Postagem
O usuário logado acessa a opção de fazer upload. São exibidas quatro opções:

  * **Enviar Arquivos**: o usuário seleciona o arquivo que quer enviar, GIF, PNG, MP4 ou JPEG. Caso o arquivo selecionado seja maior 5MB, o sistema exibe uma mensagem de erro para o usuário falando que o arquivo é muito grande.
  * **Inserir a Url de uma imagem**: o usuário insere o link da imagem e o arquivo é carregado pelo mesmo.
  * **Inserir a Url de uma video**: o usuário é redirecionado para o aplicativo mobile.
  * **Criar um meme**: o usuário é redirecionado para o site MameFull.

Após esses passos, o usuário deve inserir uma descrição para o meme, podendo classificá-lo com algumas tags e indicar as categorias ao qual o meme pertence. Caso o conteúdo seja inpróprio para menores de idade, o usuário tem a possibilidade de marcar o campo "Not safe to work" para indicar a inadequação. Ainda a possibilidade do usuário indicar o post original relacionado a sua postagem. [Referência](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Funcionalidade:-Fazer-Post)


#### Visualizar Postagens
O usuário pode clicar em uma postagem para visualizar o post. Há ainda a possibilidade do usuário selecionar quais postagens ele deseja ver, de acordo com uma categoria que seja do sue interesse. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Visualizar.png)

#### Apagar Postagens
O usuário logado acessa uma postagem que fez anteriormente e clica na opção de deletar a imagem, uma mensagem de confirmação é exibida, caso ele confirme a exclusão o post é retirado de exibição.

#### Denunciar uma postagem
O usuário logado acessa o sistema do 9gag, ao se deparar com uma publicação que o ofenda, ou seja contra as regras de uso do 9gag, ele tem a possibilidade de denunciar a postagem. Para tal, são exibidas as possíveis opções de pela qual o post é inadequado, cada motivo exibe uma mensagem personalizada explicando ao usuário o que significará aquela denúncia, de forma que o usuário possa avaliar se realmente cabe a denúncia naquela situação. O usuário ao realizar uma denúncia por violação de Direitos autorais é redirecionado para o dite SurveyMonkey. [Referência](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Funcionalidade:-Denunciar-Postagem)

#### Classificar uma postagem
O usuário ao visualizar uma postagem pode clicar um Upvote ou Downvote para avaliar a postagem feita. Caso ele ja tenha votado, e vote de novo, o voto antigo é desconsiderado e o novo voto é considerado. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Visualizar.png)

#### Comentar uma postagem
O usuário ao visualizar uma postagem pode comentá-la com texto, imagem, uma gif ou um emoticon. O usuário também pode comentar um comentário dentro da postagem, nesse caso, o 9gag marca automaticamente o autor do comentário principal no novo comentário. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Comentar.png)

#### Classificar uma postagem
O usuário ao visualizar comentários pode avaliar com um Upvote ou Downvote o comentário feito. Caso ele ja tenha votado, e vote de novo, o voto antigo é desconsiderado e o novo voto é considerado. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Visualizar.png)

#### Apagar comentário
O usuário logado visualiza um comentário que fez anteriormente e clica na opção de deletar, assim o sistema tira o comentário de exibição. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/DeletarComentário.png)

#### Compartilhar Postagem

O usuário ao visualizar uma postagem tem a opção de compartilhá-la por e-mail ou nas redes sociais. Qualquer usuário pode usar essa funcionalidade, não sendo exclusiva de usuários logados. As redes socias que o 9gag aceita compartilhamento são Facebook, Pinterest, Google+ e Twiter. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Compartilhar.png)

#### Buscar Post

O usuário pode pesquisar um post usando alguma palavra-chave. Os posts relacionados a essa palavra são exibidos para o usuário de forma que ele possa acessá-los. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Pesquisar.png)

#### Perfil

O usuário possui uma aba onde fica registrado as suas ações no 9gag, como postagens que ele realizou, comentários feitos, avaliações. Nesta aba é possível configurar as informações do seu perfil também. [Referência](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/Funcionalidades/Perfil.png)

#### Idioma do sistema

O sistema é disponibilizado apenas em inglês, assim como a grande maioria das postagens, sem possiblidade de alteração do idioma da página.

#### Multiplataforma
O sistema é disponiblizado em multiplataforma, poodendo ser acessado por meio da sua url ou pelo download de seu aplicativo oficial, disponibilizado pela Google play store e a Apple app store.

#### Propagandas
Todas as propagandas disponibilizadas no site são providas pela plataforma de anuncios do Google, a Google AdSense.

#### Cores e botões
Todos os botões possuem logos e cores condizentes com o padrão estabelecido pela grande maioria dos sites, como por exemplo botão com o simbolo do Facebook para compartilhar uma postagem no Facebook.
