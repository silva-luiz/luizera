---
title: "Meu Suporte"
date: 2026-12-11T18:00:00+08:00
draft: false
author: "Luizera do taticão"
categories: ["Code"]
tags: ["code", "javascript", "nodejs", "alexa", "vercel", "league of legends", "steam"]
thumbnail: "/image/posts/meu-suporte-capa.webp"
headline: true
---

**Meu Suporte**: "Alexa, quem eu tô enfrentando?"

<!--more-->

Cena clássica: a partida aceita, a tela de carregamento aparece e bate aquela curiosidade de saber quem tá do outro lado. O Lee Sin inimigo é Ferro ou Diamante? Aí lá vai você dar Alt+Tab, abrir o navegador, digitar o nick de cada um num site de estatística... e quando volta pro jogo já tá no minuto 1 e o Lee Sin já tá no seu Red hehe.

Eu tenho uma Alexa do lado do PC que passa o dia inteiro só tocando música e falando a previsão do tempo. Então pensei: e se ela me ajudasse a jogar? Sem tirar a mão do mouse, sem Alt+Tab, só perguntando.

Assim nasceu o **Meu Suporte**.

{{< figure src="/image/posts/meu-suporte-capa.webp" title="A ideia em uma imagem" >}}

## O que ele faz

O Meu Suporte é uma **skill pra Alexa**, em português, que responde por voz umas perguntas sobre as minhas contas de jogo. É só falar "Alexa, pergunta pro meu suporte..." e completar com uma destas:

| Pergunta | O que ela responde |
|---|---|
| "quem eu tô enfrentando?" | A fila e os cinco inimigos da partida que tá rolando, com o elo de cada um |
| "qual meu elo?" | Elo, PDL e vitórias e derrotas na Solo/Duo |
| "como eu fui hoje?" | Quantas partidas, quantas vitórias, campeão mais jogado e KDA médio do dia |
| "algum jogo da minha lista tá em promoção?" | Até 5 jogos da minha wishlist da Steam em promoção, do maior desconto pro menor |
| "quantas horas eu tenho de Elden Ring?" | As horas que eu tenho de qualquer jogo da minha biblioteca da Steam |
| "qual o jogo grátis da Epic?" | O jogo grátis da semana na Epic e até quando ele fica de graça |

A estrela do show é a primeira: o **espião da partida**. Você pergunta na tela de carregamento e ela responde algo tipo *"Ranqueada solo. Inimigos: Ahri, Ouro 2. Lee Sin, Platina 4..."*. Pronto, você já sabe de quem ter medo antes de sair da base.

O "como eu fui hoje?" é aquele que você pergunta no fim da noite e se arrepende de ter perguntado ksksks.

## A regra de ouro: falar pouco

Uma coisa que eu defini logo no começo é que a resposta tem que ser **curta**. Ninguém quer uma Alexa narrando um parágrafo enquanto tá tentando farmar. Então toda resposta tem no máximo uns 10 segundos de fala, com o mais importante primeiro.

E outra: **nada de silêncio ou erro genérico**. Se algo der errado, ela fala o que foi: "Você não está em partida agora", "Seu perfil da Steam está privado", "A Riot não respondeu, tenta de novo". Se for partida de Arena, ela avisa que o espião só funciona no 5 contra 5. Aquele "Desculpe, houve um problema com a skill" não aparece (pelo menos essa é a ideia hehe).

## A saga do nome

Essa parte merece uma seção só pra ela, porque foi a mais engraçada do projeto.

Pra conversar com uma skill, você precisa falar o **nome de invocação** dela: "Alexa, pergunta pro *fulano*...". Eu queria um nome curto e marcante. Escolhi **Neo**. Parecia perfeito.

Só que eu falo "Niu", e a Alexa ouvia **"nil"**. Tipo o `nil` de programação mesmo. Ok, então vamos chamar de "nil" já que é isso que ela entende! Funcionou... às vezes. Aí tentei falar "Néo", do jeito aportuguesado. Às vezes também.

Desisti do Neo e fui pra **Barão** (o Barão Na'Shor, né). Aí o console da Alexa me avisou que o nome de invocação precisa ter **pelo menos duas palavras**. Beleza: **Meu Sup**, de suporte, já que a ideia é ele me dar suporte no jogo. O console aceitou, eu falei "meu sup" e a Alexa simplesmente não sabia o que era "sup".

Sexta tentativa: **Meu Suporte**. Reconheceu de primeira. Seis nomes num dia só, mas agora tem nome e ninguém mexe mais.

{{< figure src="/image/posts/meu-suporte-saga.webp" title="Descansem em paz, Neo, nil, Néo, Barão e Meu Sup" >}}

E o reconhecimento de voz apronta também com o nome dos jogos e das lojas. A Alexa às vezes escreve "Steam" como **"stim"**, "Epic" como **"épica"** e "PDL" como **"pontos de liga"**. Então o modelo de frases da skill tem essas grafias alternativas todas, pra ela entender o que eu quis dizer mesmo quando ouve torto.

Pra achar o jogo nas horas jogadas, tem uma busca que perdoa erro: primeiro procura o nome exato, depois um nome que contenha o que eu falei, e por último o nome mais parecido (usando a distância de Levenshtein, pra quem curte). Então "elden ring", "Elden Ring" ou "elden rin" caem todos no mesmo jogo.

## Do outro lado da Alexa

Agora a parte técnica. Quando você fala com a Alexa, a nuvem da Amazon transforma a voz em texto, descobre qual pergunta você fez (o que eles chamam de **intent**) e manda uma requisição pro servidor da skill. O servidor busca a resposta e devolve o texto que a Alexa vai falar.

{{< figure src="/image/posts/meu-suporte-fluxo.webp" title="O caminho da pergunta até a resposta" >}}

O servidor é feito em **Node.js** com o **ASK SDK** (o kit oficial da Amazon pra skills), e as informações vêm de três lugares:

- **Riot API**: elo, partida ao vivo e histórico de partidas do LoL. Os nomes dos campeões vêm do **Data Dragon**, a base pública da Riot.
- **Steam Web API**: wishlist, preços e biblioteca de jogos.
- **Epic Games Store**: o endpoint público das promoções, que diz qual jogo tá de graça.

### Os 8 segundos

O maior desafio técnico foi o tempo. A Alexa espera **uns 8 segundos** pela resposta. Passou disso, ela desiste e fala aquele erro genérico que eu queria evitar.

Parece bastante, mas o espião, por exemplo, precisa achar a partida, buscar os campeões e depois pegar o elo dos cinco inimigos. Então essas buscas rodam **em paralelo**, com um limite de quantas ao mesmo tempo pra não estourar o limite de requisições da Riot. E o que não muda toda hora, tipo a lista de campeões, fica num **cache** em memória.

O resumo do dia é o mais pesado, porque precisa buscar partida por partida. Se a Riot estiver lenta, ele para de buscar depois de uns 4 segundos e responde com o que já conseguiu, avisando quantas partidas considerou. Melhor uma resposta parcial do que nenhuma.

### Custo zero

Outra regra do projeto: **não gastar nada**. A ideia original era usar o plano gratuito de hospedagem da própria Amazon pras skills, o tal do *Alexa-hosted*. Só que, no meio do projeto, descobri que a Amazon parou de criar skills desse tipo em **8 de dezembro de 2026**, uns dias antes de eu começar. Timing perfeito.

Plano B: o servidor virou uma **função serverless na Vercel**, no plano gratuito. Como a URL fica aberta na internet, o servidor confere a **assinatura digital** de cada requisição, pra ter certeza de que ela veio mesmo da Amazon. Se alguém tentar chamar o endpoint direto, leva um erro na cara.

As APIs também são todas gratuitas. A da Riot tem um detalhe: a chave de desenvolvimento expira a cada 24 horas, então pedi uma **Personal API Key**, que é de graça e não expira, só precisa ser aprovada por eles.

### Testes

O projeto tem **66 testes** com o test runner nativo do Node, sem nenhuma biblioteca extra. Eles usam respostas reais das APIs salvas em arquivo, então dá pra testar tudo sem gastar requisição nem depender da internet. Tem teste pra conversão do elo pra português (ninguém quer ouvir "GOLD II"), pra soma do KDA, pra busca de jogos com nome errado e por aí vai.

E como nos últimos projetos, esse também foi feito com o Cláudio Códigos. Primeiro a gente escreveu o design (o que a skill faz, o que ela *não* faz e o que seria fracasso mesmo funcionando), depois um plano dividido em tarefas, e aí foi implementando uma por uma, com teste antes do código.

## E agora?

A skill tá em **modo de desenvolvimento**, então só funciona na minha Alexa, com as minhas contas. Ela é bem pessoal mesmo: o Riot ID e o SteamID ficam configurados no servidor. Publicar na loja da Alexa pra todo mundo usar ia exigir login de cada usuário, e isso fica pra outra hora.

Agora é usar no dia a dia e ir anotando as frases que ela não entende. Pra próximas versões, umas ideias:

- **Fila Flex** no "qual meu elo?";
- **TFT** e **Valorant**;
- avisar quando um jogo da wishlist entrar em promoção, sem eu precisar perguntar.

Se tiver uma Alexa parada aí na sua mesa também, fica a dica: ela pode fazer bem mais do que tocar música. E se o nome da sua skill não pegar de primeira, relaxa, o meu precisou de seis tentativas ksksks.
