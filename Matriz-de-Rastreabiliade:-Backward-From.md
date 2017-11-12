# Histórico de Revisão

| Data | Responsável | Versão | Mudança realizada |
|:----:| ----------- |:------:| ----------------- |
| **05/11/17** | Ateldy Brasil, Bruno Matias, Carlos Aragon, Daniel Marques, Wallacy Braz e Iasmin Mendes | 0.1  | [Primeira Versão](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Matriz-de-Rastreabiliade:-Backward-From---Vers%C3%A3o-0.1) |
| **11/11/17** |  Iasmin Mendes | 1.0  | Adição dos RichPictures |

## Matriz de Rastreabiliade: Backward From

### Requisitos Funcionais

| ID | Requisito Funcional | RitchPicture / Argumentação | Processo de Elicitação | Dependência | Ator/Envolvido |
|---|---|---|---|---|---|
| RF01 | O sistema deve ter todo o conteúdo divido em categorias | | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br>[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF02<br>RF17| Usuário não logado <br> Usuário logado <br> |
| RF02 | O usuário deve indicar a qual categoria pertence o meme quando faz a publicação. | | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF04<br>RF27 | Usuário logado <br> |
| RF03 | O usuário deve dar uma descrição para a sua publicação. | [RP01](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/RichPicture:-Geral---Vers%C3%A3o-0.1)|[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF04<br>RF27 | Usuário logado <br> |
| RF04 | O sistema deve permitir a publicação de imagens, videos e gifs. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br>[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF27 | Usuário logado <br> |
| RF05 | O usuário pode indicar o post original ao fazer uma publicação. | |[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF04<br>RF27 | Usuário logado <br> |
| RF06 | O usuário deve indicar se o conteúdo postado é inadequado para menores de idade. | |[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF04<br>RF27 | Usuário logado <br> |
| RF37 | O usuário deve poder denunciar um comentário. | | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br>[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF08<br>RF27 | Usuário logado <br> |
| RF38 | O usuário deve poder denunciar uma postagem. | [RP01](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/RichPicture:-Geral---Vers%C3%A3o-0.1)|[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br>[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF08<br>RF27 | Usuário logado <br> |
| RF07 | O tamanho limite para um arquivo é 5MB. | |[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br> | RF04<br>RF27 | Usuário logado <br> |
| RF08 | Os posts devem permitir um sistema de comentários. | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Introspecção](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Introspecção)<br>| RF04<br>RF27 | Usuário logado <br> |
| RF09 | O usuário pode usar texto, imagem, gif ou emoticons para comentar. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF08<br>RF27 | Usuário logado <br> |
| RF10 | O usuário pode classificar um comentário. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF04<br>RF27 | Usuário logado <br>
| RF11 | Os comentários devem ser classificados em Fresh ou Hot | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF10 | Usuário logado <br> |
| RF12 | O usuário pode apagar um comentário realizado por ele anteriormente | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF08<br>RF27 | Usuário logado <br> |
| RF13 | O usuário pode responder o comentário de outro usuário em uma postagem. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF08<br><br>RF27 | Usuário logado <br> |
| RF14 | O sistema deve permitir aos usuários qualificarem os posts (upvote e downvote). | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br> | RF27 | Usuário logado <br> |
| RF15 | O usuário do sistema poderá reportar posts inapropriados. | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Introspecção](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Introspecção)<br>| RF27 | Usuário logado <br> |
| RF16 | Os posts de conteudo adulto deverão ser ocultos de usuários não logados. | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | RF27 | Usuário logado <br> |
| RF17 | O sistema deverá possuir sistema de tags entre posts. | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> |  | Usuário logado <br> Usuário não logado |
| RF18 | O sistema deverá permitir que usuários coloquem o post em uma ou mais das categorias disponíveis. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | RF04<br>RF27 | Usuário logado <br> |
| RF19 | O usuário deve poder pesquisar um post usando palavras-chaves relacionadas ao mesmo. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF17 | Usuário logado <br>Usuário não logado |
| RF20 | O site deverá prover facilidades de compartilhamentos em redes sociais(facebook, google+, twitter e pinterest) | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Introspecção](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Introspecção)<br>[Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| | Usuário logado <br> Usuário não logado |
| RF21 | O sistema deve funcionar como uma rede social | [Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br> | RF20 <br> RF14 <br> RF08 <br> RF10 <br> RF13 | Usuário logado <br> Usuário não logado|
| RF22 | O sistema deverá ter dois tipos de usuários diferentes. | [Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br>[Introspecção](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Introspecção)<br>| |
| RF23 | O sistema deverá permitir que usuários acessem o perfil de outros por meio de comentários. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | | Usuário logado <br> Usuário não logado|
| RF24 | O sistema deverá permitir o uso de espaços para propragandas. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | | Usuário logado <br> Usuário não logado|
| RF25 | O sistema deverá permitir que o usuário escolha entre modo diurno e noturno. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | | Usuário logado <br> Usuário não logado|
| RF26 | O sistema deverá permtir o usuário a realizar cadastro. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF21 | Usuário não logado <br> |
| RF27 | O sistema deve permitir o usuário efetuar login numa conta já cadastrada. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF26 | Usuário não logado <br> |
| RF28 | O sistema deve permitir login por meio de redes sociais(Facebook e Google+). | [Brainstorming](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Brainstorming)<br> [Introspecção](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Instrospecção)<br>| RF26 | Usuário não logado <br> |
| RF29 | O usuário pode acessar o registro das ações que ele fez no 9gag em seu perfil. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF27 | Usuário logado <br> |
| RF30 | O usuário poderá editar, visualizar e excluir sua conta. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | RF27 | Usuário logado <br> |
| RF31 | O usuário poderá editar, visualizar e excluir seu perfil. |[Entrevista](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Entrevista)<br> | RF27 | Usuário logado <br> |
| RF32 | O tamanho da imagem do avatar do usuário deve ser de no máximo 2MB. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF31<br>RF27 | Usuário logado <br> |
| RF33 | O sistema deve permitir o usuário realizar cadastro por meio de redes sociais(Facebook e Google+). | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF21 | Usuário não logado <br> |
| RF34 | O sistema deve permitir o usuário conectar ou desconectar as redes sociais(Facebook e Google+) em sua conta quando quiser. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF27 | Usuário logado <br> |
| RF35 | O sistema deve impedir o usuário logado de mudar seu campo de gênero | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| RF27 | Usuário logado <br> |
| RF36 | A senha do usuário deverá ser criptografada. | [Especificação Suplementar](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Especifica%C3%A7%C3%A3o-Suplementar) | | Usuário não logado <br> |

---

### Requisitos Não Funcionais

| ID | Requisito Não Funcional | Processo de Elicitação | Dependência | Ator/Envolvido |
|---|---|---|---|---|
| RNF01 | Conteúdo deve ser agradável | [NFR: Conteúdo deve ser Agradável](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/NFR/NFR_ConteúdoAgradavel.png) | | Usuário logado <br> Usuário não logado|
| RNF02 | Interface deve ser visualmente simples e atrativa | [NFR: Interface simples e intuitiva](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/NFR/NRF_InterfaceSimplesIntuitiva.png) | RF18 | Usuário logado <br> Usuário não logado|
| RNF03 | Usuário deve se sentir seguro para se expressar | [NFR: Conforto para se expressar](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/NFR/NFR_Expressar.jpg) | | Usuário logado |
| RNF04 | Fácil aprendizagem do sistema por parte do usuário | [NFR: Fácil Aprendizagem](https://raw.githubusercontent.com/wiki/carlosaragon/Requisitos-9GAG-2-2017/imagens/NFR/NFR_ConteúdoAgradavel.png) | | Usuário logado <br> Usuário não logado|
| RNF05 | O número de cliques para conseguir visualizar qualquer conteúdo não deverá superar 3 cliques. |[Especificação Suplementar](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Especifica%C3%A7%C3%A3o-Suplementar) | | Usuário logado <br> Usuário não logado|
| RNF06 | O sistema deve mostrar posts de forma que no mínimo dois posts possam ser visualidados na tela. | [Especificação Suplementar](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Especifica%C3%A7%C3%A3o-Suplementar) | |
| RNF07 | O sistema deverá ficar online 24/7. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
| RNF08 | O sistema deverá ser disponibilizado apenas em inglês. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
| RNF09 | O sistema deverá ser disponibilizado em multiplataforma | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
| RNF10 | As propragrandas deverão ser supridas por adsense. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
| RNF11 | Os botões devem possuir logos e cores familiares aos usuários. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
| RNF12 | Conteúdos muito violentos ou relacionados a práticas ilegais são considerados conteúdos inapropriados. | [Observação Participativa](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observação-Participativa)<br>| |
