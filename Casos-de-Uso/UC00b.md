# Especificação de Caso de Uso

## Histórico da Revisão

| Data | Versão | Descrição | Autor |
|:----|:-------:|:---------:|:-----:|
| 24/09/2017 | 1.0 | Descrição, Atores, Pré-Condição, Pós-Condição, Regra de Negócio, Fluxo Principal e Fluxo Alternativo. | Daniel Marques |

## UC00b - Compartilhar no Google+

### Descrição

Realizar a função de compartilhar postagem para a rede social Google+, assim postando o meme no perfil do usuário.

### Atores

* Usuário logado
* Usuário não registrado
* Usuário registrado

### Pré-condição

* Ter acontecido o Caso de Uso [UC00a - Compartilhar Postagem em Rede Social](https://github.com/carlosaragon/Requisitos-9GAG-2-2017/wiki/UC00b)

### Pós-condição

* A postagem é publicada no perfil do usuário da rede social Google+.

### Regras de Negócios

* [RN01] O usuário deve ter pelo menos uma conta registrada no Google+.

### Fluxo Principal

1. O usuário não registrado, registrado ou logado clica no botão com o símbolo de reticências.
2. O sistema abre mais opções de compartilhamento.
3. O usuário não registrado, registrado ou logado clica na opção Google+.
4. O sistema redireciona o usuário não registrado, registrado ou logado para a página de postagem em sua conta do Google+ se já estiver logado. [FA01]

### Fluxo Alternativo

#### [FA01] - O usuário não fez login com sua conta do Google+

1. O sistema redireciona o usuário não registrado, registrado ou logado para a página de login do Google+.
2. O usuário não registrado, registrado ou logado faz login na conta do Google+.
3. O sistema retorna para o passo 2 do fluxo principal.
