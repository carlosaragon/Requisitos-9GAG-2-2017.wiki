# Especificação Suplementar

## Histórico de Revisão

| Data | Responsável | Versão | Mudança realizada |
|:----:| ----------- |:------:| ----------------- |
| **23/09/17** | Carlos Aragon | 0.1  | Primeira versão da Especificação Suplementar |
| **23/09/17** | Bruno Matias Casas | 0.2  | Adição dos requisitos de design|
| **12/11/17** | Ateldy Brasil  | 0.3  | Remoção do Requisito de Design Nove - Modo Noturno|
| **12/11/17** | Revisão  | 1.0  | Revisão |
| **12/11/17** | Wallacy Braz | 1.1 | Links para Observação participativa criados |
| **13/11/17** | Daniel Marques | 1.2 | Correção do primeiro requisíto de confiabilidade, correção do requisíto de usabilidade cinco, adição dos Casos de Uso restantes e detalhamento de ícones intuitivos e tamanho de tela.  |

## Introdução

Este documento apresenta os requisitos de sistema que não foram identificados nos Casos de Uso presentes no Modelo de Casos de Uso. Entre estes requisitos estão incluídos: os atributos de qualidade do sistema a ser criado, incluindo requisitos de usabilidade, desempenho e suportabilidade. Além de outros requisitos, como sistemas operacionais e ambientes, requisitos de compatibilidade e restrições de design.

## Finalidade

A finalidade deste documento é definir os requisitos do sistema do site 9gag. Esta Especificação Suplementar lista os requisitos que não são imediatamente capturados no modelo de  casos de uso o. As Especificações Suplementares e o modelo de casos de uso, juntos, capturam um conjunto completo de requisitos do sistema.


## Escopo
Essa especificação define os requisitos não-funcionais associados ao site 9gag, que serão definidos por alunos da disciplina de Requisitos de Software, da Faculdade UnB Gama.

## Definições, Acrônimos e Abreviações

* 9GAG: nome do site de compartilhamento de conteúdo humorístico.
* Memeful: nome do site de criação de meme.
* meme: tipo de conteúdo humorístico sendo uma imagem, vídeo ou GIF.
* GIF: tipo de mídia.

## Referências

1. Diagrama de casos de uso - Grupo 05.
1. Especificação dos casos de uso - Grupo 05.

## Visão Geral

Este documento apresenta os requisitos suplementares distribuídos em funcionalidade, usabilidade, confiabilidade, desempenho, suportabilidade e interfaces.

## Funcionalidade

Os requisitos funcionais são capturados através dos casos de uso definidos:

* [UC01 - Fazer Cadastro](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC01)
* [UC02 - Fazer login](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC02)
* [UC05 - Deslogar](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC05)
* [UC06 - Fazer Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC06)
* [UC10 - Apagar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC10)
* [UC11 - Visualizar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC11)
* [UC12 - Visualizar postagem por categoria](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC12)
* [UC13 - Denunciar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC13)
* [UC14 - Classificar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC14)
* [UC15 - Comentar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC15)
    * [UC16 - Comentar Postagem com gif](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC16)
    * [UC17 - Comentar Postagem com imagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC17)
* [UC18 - Visualizar Comentários](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC18)
* [UC19 - Visualizar Comentários por categoria](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC19)
* [UC20 - Responder Comentários](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC20)
* [UC21 - Classificar Comentários](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC21)
* [UC45 - Denunciar Comentários](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC45)
* [UC22 - Deletar Comentario](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC22)
* [UC23 - Compartilhar Postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC23)
  * [UC37 - Compartilhar Postagem em Rede Social](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC37)
      * [UC38 - Compartilhar no Google+](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC38)
      * [UC24 - Compartilhar no Facebook](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC24)
      * [UC25 - Compartilhar no Pinterest](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC25)
      * [UC26 - Compartilhar no Twitter](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC26)
  * [UC27 - Compartilhar postagem no E-mail](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC27)
* [UC28 - Pesquisar post](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC28)
* [UC30 - Acessar meu perfil](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC30)
* [UC31 - Acessar Overview do perfil](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC31)
* [UC32 - Acessar meus posts](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC32)
* [UC33 - Acessar meus upvotes](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC33)
* [UC34 - Acessar meus comentários](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC34)
* [UC35 - Configurar minha conta](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC35)
* [UC36 - Configurar meu perfil](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC36)
* [UC39 - Fazer login com redes sociais](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC39---Fazer-login-com-redes-sociais)
    * [UC40 - Logar com o Facebook](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC40---logar-com-o-Facebook)
    * [UC41 - Logar com o Google+](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC41---Logar-com-o-Google)
* [UC42 - Criar meme](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC42)
* [UC43 - Voltar ao topo](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC43)
* [UC44 - Ver notificações](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC44)

## Usabilidade

* O número de cliques para conseguir visualizar qualquer conteúdo não deverá superar 3 cliques.
* O sitema deve mostrar posts de forma que no mínimo um post e o começo de outro em seguida possam ser visualizados numa tela de 14 polegadas ou maior.
* Facilidade de uso.  
* O sistema terá ícones intuitivos (ícones com símbolos referentes à cada função) que direcionam o uso do sistema pelo usuário. [Observação participativa - Cores e botões](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cores-e-bot%C3%B5es).
* Para cada tipo de usuário haverá um nível de permissão diferente.

### Requisito de Usabilidade Um
  O sistema deve fornecer rápido acesso a qualquer funcionalidade.

### Requisito de Usabilidade Dois
O sistema deve fornecer uma publicação atras da outra para para induzir os usuários a ficarem mais tempo no site. 

### Requisito de Usabilidade Três
O sistema deve ser simples para qualquer tipo de usuário, sua interface deve ser dinâmica para manter e atrair usuários para o site.

### Requisito de Usabilidade Quatro
O sistema deve ser simples para qualquer tipo de usuário, sua interface deve ser dinâmica para manter e atrair usuários para o site, contendo ícones demonstrativos. [Observação participativa - Cores e botões](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cores-e-bot%C3%B5es)

### Requisito de Usabilidade Cinco
O sistema deve manter a maior parte da interface a mesma para cada tipo de usuário, apenas adicionando alguns detalhes sobre a mesma de acordo com o nível de cada tipo de usuário.

## Confiabilidade
* A senha do usuário deverá ser guardada de forma segura.
* O sistema deverá ficar online 24/7.
* Spam, pornografia, ódio e bullying, auto-mutilação, conteúdo violento, sangrento ou prejudicial, pornografia infantil, atividades ilegais e uso de drogas, conteúdo enganoso, violação de direitos autorais são considerados conteúdos inapropriados. [UC13](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC13)
* O site deverá implementar um bom sistema de SEO.
* O sistema deve oferecer anonimato ao usuário autor do meme.

## Desempenho
O sistema deverá ter um desempenho tal que o usuário não deverá experimentar um tempo de resposta maior que 1 segundo.

## Suportabilidade
O sistema deverá ser multiplataforma

### Requisito de suportabilidade um
O usuário será capaz de usar o sistema através de navegadores com suporte a HTML5, CSS3 e JavaScript, como o Google Chrome, Firefox, Internet Explorer, entre outros.

## Restrições de Design

### Requisito de Design Um
O sistema deverá ser disponibilizado apenas em inglês. [Observação participativa - Idioma do sistema](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#idioma-do-sistema)

### Requisito de Design Dois
O sistema deverá ter as propagandas supridas por AdSense. [Observação participativa - Propagandas](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#propagandas)

### Requisito de Design Três
O sistema deverá haver uma guia de categoria de postagem no topo da página.[Observação participativa - Criar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#criar-postagem)

### Requisito de Design Quatro
O sistema deverá ter opções para compartilhamento, comentário e classificação para cada postagem, localizado abaixo da postagem.[Observação participativa - Compartilhar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#compartilhar-postagem), [Observação participativa - Comentar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#comentar-uma-postagem), [Observação participativa - Classificar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#classificar-uma-postagem)

### Requisito de Design Cinco
O sistema deverá ter um botão de login e registro no topo da página, e ao usuário realizar o login em sua conta deverá desaparecer. [Observação participativa - Cadastrao](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cadastro), [Observação participativa - Login](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#login)

### Requisito de Design Seis
O sistema deverá se ajustar de forma responsiva, ou seja, ajustando todo o conteúdo da tela à plataforma que o usuário estiver utilizando.

### Requisito de Design Sete
Os botões de compartilhamento deverão ser apropriados á rede social. [Observação participativa - Cores e botões](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cores-e-bot%C3%B5es)

### Requisito de Design Oito
Todo botão de report deverá ser vermelho. [Observação participativa - Cores e botões](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cores-e-bot%C3%B5es)

## Requisitos de Sistema de Ajuda e de Documentação de Usuário On-line

O sistema deverá disponibilizar uma ajuda online, descrevendo as operações básicas que o sistema permite.
O sistema deverá disponibilizar ao usuário informações básicas de funcionamento durante as diversas operações possíveis.

## Interfaces

Esta seção define as interfaces que devem ser suportadas pelo aplicativo. Ela deve conter especificidades, protocolos, portas e endereços lógicos adequados, entre outros, para que o software possa ser desenvolvido e verificado em relação aos requisitos de interface.

### Interfaces de Usuário

O sistema irá prover uma interface gráfica completa ao usuário  que possibilitará ao mesmo a capacidade de interagir com todas as suas funcionalidades, respeitando todas as predefinições de usabilidade e de acesso.
### Interfaces de Hardware

O servidor deverá estar devidamente equipado com hardware capaz de prover uma interface de comunicação com máquinas clientes segundo os requisitos de confiabilidade e desempenho.

### Interfaces de Software

* JavaScript
* HTML5
* CSS3

### Interfaces de Comunicações
* O sistema deverá ter uma interface de comunicação que possibilitará uma ligação com outro sistema de criação de meme chamado Memeful. [Observação participativa - Criar post](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#criar-postagem)
* O sistema deverá ter uma interface de comunicação que possibilitará o registro de uma conta no site pelas redes sociais Google+ e Facebook. [Observação participativa - Cadastro](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#cadastro)
* O sistema deverá ter uma interface de comunicação que possibilitará compartilhamento de postagem com as redes sociais (Google+, Facebook, Pinterest e Twitter).[Observação participativa - Compartilhar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#compartilhar-postagem)
* O sistema deverá ter uma interface de comunicação que possibilitará o envio do link da postagem por e-mail.[Observação participativa - Compartilhar postagem](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/Observa%C3%A7%C3%A3o-Participativa#compartilhar-postagem)