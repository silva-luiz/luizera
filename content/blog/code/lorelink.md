---
title: "LoreLink"
date: 2026-12-08T22:00:00+08:00
draft: false
author: "Luizera do taticão"
categories: ["Code"]
tags: ["code", "java", "spring", "nextjs", "react", "league of legends", "jogo"]
thumbnail: "/image/posts/lorelink-capa.webp"
headline: true
---

**LoreLink**: o que a Cassiopeia tem a ver com a Caitlyn?

<!--more-->

Quem joga League of Legends há bastante tempo sabe que a lore do jogo é muito maior do que parece. Tem conto, quadrinho, cinemática, série da Netflix, árvore genealógica, facção secreta, rivalidade de infância... e tudo isso vai ligando os campeões uns aos outros de jeitos que ninguém imagina. Tipo, você sabia que dá pra sair da Cassiopeia e chegar na Caitlyn em quatro passos? Eu também não sabia, até fazer esse jogo.

Daí nasceu o **LoreLink**.

## O que é

O LoreLink é um jogo de navegador em que você recebe **dois campeões** e precisa ligar um ao outro por uma corrente de **laços da lore**. É tipo aquele jogo de ligar atores pelos filmes que eles fizeram juntos, só que aqui é campeão → laço → campeão → laço → ... até chegar no destino.

E o detalhe que faz o jogo ficar legal: **não basta saber quem conhece quem, você tem que dizer por quê**. Não vale "ah, a Jinx e a Vi são irmãs, então tá ligado". Você precisa colocar o laço no tabuleiro: "A Família de Vander". E o jogo confere.

{{< figure src="/image/posts/lorelink-capa.webp" title="A tela inicial do LoreLink" >}}

## Como funciona

Cada partida sorteia um campeão de **início** e um de **destino**. No meio do tabuleiro tem uma caixinha de busca onde você digita ou um **laço** (que envolva alguém que já tá no tabuleiro) ou um **campeão** (que faça parte de um laço que você já colocou). A cada jogada certa o tabuleiro vai crescendo, como uma constelação, até você conectar as duas pontas.

Os laços são de sete tipos:

- **Família**: irmãos, pais e filhos, primos.
- **Relação**: rivais, mentores, amigos e amores.
- **Conto**: aparecem juntos num conto oficial.
- **Cinemática**: dividem a cena numa cinemática oficial.
- **Quadrinho**: estão no mesmo quadrinho oficial.
- **Evento**: participaram do mesmo acontecimento, tipo uma guerra ou um golpe.
- **Facção**: fazem parte da mesma ordem ou organização.

{{< figure src="/image/posts/lorelink-tabuleiro.webp" title="Partida em andamento: Cassiopeia → A Rosa Negra → LeBlanc → A Rosa Negra contra os Medarda → ..." >}}

Se errar, o jogo te avisa o motivo: o laço não existe, o campeão atual não tá nesse laço, o campeão que você escolheu não tá nele... E dá pra abrir galhos, voltar pra qualquer ponto do caminho, desfazer, reiniciar e, se a coisa apertar, pedir uma **dica**.

### A pontuação

Você começa com 1000 pontos e vai perdendo conforme:

- usa **laços a mais** do que o menor caminho possível (-150 cada);
- **erra** (-25 cada);
- **abre galhos** que não deram em nada (-10 por passo);
- pede **dica** (-100 cada).

No fim aparece o seu caminho, o menor caminho possível e o link da fonte oficial de cada laço que você usou. Então além de jogar, você ainda sai aprendendo lore.

{{< figure src="/image/posts/lorelink-resultado.webp" title="Cheguei no menor caminho, mas com 7 dicas... 300 pontos, nada a comemorar" >}}

Também tem o **desafio do dia** (o mesmo par pra todo mundo, bom pra comparar com os amigos), o histórico das suas partidas, um botão pra compartilhar o resultado como imagem e **60 conquistas** pra ir liberando.

{{< figure src="/image/posts/lorelink-conquistas.webp" title="As conquistas" >}}

## Nada de lore inventada

Essa foi a regra mais importante do projeto: **todo laço tem que ter uma fonte oficial da Riot**, e cada campeão do laço tem que estar citado nessa fonte. Nada de "acho que eles se conhecem", nada de teoria da comunidade, nada de wiki como fonte única. As fontes valendo são o site do Universe (biografias e contos), os quadrinhos e as cinemáticas oficiais, e a série **Arcane**.

Hoje são **109 laços verificados**, e dá pra ver todos eles na página de Laços, com filtro por tipo, região e campeão, e o link pra fonte de cada um (cuidado que ali tem spoiler dos caminhos hehe).

{{< figure src="/image/posts/lorelink-lacos.webp" title="A página com todos os laços e as fontes" >}}

Montar essa base foi a parte mais trabalhosa. Teve que ler biografia por biografia, conto por conto, e uns campeões simplesmente não se ligam a ninguém de fora do grupinho deles. Rakan e Xayah, por exemplo, só falam um do outro (casal grudento né). Mas o grupo principal já tem mais de 100 campeões conectados, de Demacia até Zaun.

## Funciona no celular também

No computador o tabuleiro é uma constelação que dá pra arrastar e dar zoom. No celular ele vira uma trilha vertical, mais fácil de usar com o dedo. E o site tem versão em **português e inglês**, com troca no cabeçalho.

{{< figure src="/image/posts/lorelink-celular.webp" title="A versão do celular" >}}

## Do outro lado da Fenda

Agora a parte que o jogador não vê. O LoreLink é dividido em três partes:

- **Backend em Java 25 com Spring Boot**: é ele quem manda no jogo. Valida cada jogada, calcula a pontuação, sorteia os desafios e gera as dicas. O front não decide nada, então não dá pra roubar mexendo no navegador.
- **Frontend em Next.js com React, TypeScript e Tailwind**: a constelação, a trilha do celular, as páginas de laços, partidas e conquistas.
- **PostgreSQL**, com as migrações feitas pelo Flyway.

A lore fica num **arquivo YAML por laço**, dentro do próprio repositório, com tipo, resumo, fontes e membros. Quando o backend sobe, ele lê todos esses arquivos, valida tudo (se tiver um erro, nada é importado) e monta um **grafo em memória** com campeões e laços. Pra sortear um desafio, ele roda uma **busca em largura (BFS)** nesse grafo e só aceita pares que se ligam em 2 a 4 laços, pra não ficar nem fácil demais nem impossível. A mesma BFS calcula o menor caminho que aparece no final e as dicas.

Os dados dos campeões (nomes, títulos, retratos e splash arts) vêm do **Data Dragon**, a base pública da Riot, que é sincronizada sozinha quando sai uma versão nova do jogo.

E pra rodar na internet sem gastar nada: o front tá na **Vercel**, o backend num container Docker no **Render** e o banco no **Neon**, tudo no plano gratuito. O único porém é que o Render dorme depois de 15 minutos parado, então a primeira partida do dia demora uns segundinhos pra começar.

O backend tem mais de 100 testes (com Testcontainers subindo um Postgres de verdade) e o front outros 100 com Vitest e Testing Library.

## Quero jogar!

Por enquanto o LoreLink tá num **beta fechado**, rodando só com os amigos. Como ele usa coisas da Riot (nomes, imagens e a lore dos campeões), as regras de fan project deles são bem rígidas com jogos, então antes de abrir pra todo mundo eu vou pedir o OK da Riot. Se quiser testar, me chama que eu te mando o link.

Sugestões de laços que eu deixei passar são mais que bem-vindas (com fonte, por favor ksksks).

---

<small>O LoreLink não é endossado pela Riot Games e não reflete as visões ou opiniões da Riot Games nem de ninguém oficialmente envolvido na produção ou no gerenciamento das propriedades da Riot Games. Riot Games e todas as propriedades associadas são marcas comerciais ou marcas registradas da Riot Games, Inc.</small>
