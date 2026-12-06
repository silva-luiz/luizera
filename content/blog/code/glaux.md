---
title: "Glaux"
date: 2026-12-06T20:00:00+08:00
draft: false
author: "Luizera do taticão"
categories: ["Code"]
tags: ["code", "python", "ia", "tradutor", "legendas"]
thumbnail: "/image/posts/glaux-produto.png"
headline: true
---

**Glaux**: legenda em português pra qualquer reunião, vídeo ou live em inglês e espanhol.

<!--more-->

Sabe aquela reunião em inglês que você passa concordando com a cabeça, falando "yes, yes, sure" e torcendo pra ninguém te perguntar nada? Ou aquele vídeo no YouTube que é exatamente o que você precisava, mas o cara fala rápido demais e a legenda automática traduz "deploy" como "implantar uma pessoa"? Pois é, eu também.

Aí juntei a fome com a vontade de comer e criei o **Glaux**.

## O que é

O Glaux é um app pra Windows que escuta tudo que tá tocando no seu computador e mostra **legendas em português na hora**, numa janelinha que fica sempre por cima das outras. Funciona com reunião no Teams, Zoom ou Meet, vídeo no YouTube, curso gringo, live, podcast, o que você quiser. Se tá saindo som do PC, ele legenda.

Por enquanto ele entende **inglês e espanhol**, e já descobre sozinho qual dos dois a pessoa tá falando. Então se na mesma reunião tiver um americano e um mexicano, ele vai trocando de idioma sem você precisar mexer em nada.

Ó ele funcionando numa reunião (aperta o play e põe em tela cheia):

<figure>
<video src="/image/posts/glaux-reuniao.mp4" poster="/image/posts/glaux-reuniao-poster.webp"
    width="1920" height="1080" controls muted loop playsinline preload="metadata"></video>
<figcaption>Uma reunião simulada com o Glaux legendando em tempo real</figcaption>
</figure>

Enquanto a pessoa ainda tá falando, aparece uma prévia em azul, e quando ela termina a frase a legenda final aparece em branco, mais ou menos meio segundo depois. Em cima de cada legenda fica o que foi dito no idioma original, que é ótimo pra quem tá aprendendo inglês e quer ir comparando.

{{< figure src="/image/posts/glaux-janela.png" title="A janelinha do Glaux de pertinho" >}}

## Por que "Glaux"?

*Glaux* é "coruja" em grego antigo, a corujinha da Atena, a deusa da sabedoria. E corujas ficam de olho em tudo e escutam tudo, então combinou. Daí veio o ícone: uma coruja de olhão aberto, prestando atenção em tudo que é dito na reunião. Bem mais do que a gente às vezes.

{{< figure src="/image/posts/glaux-icone.png" title="O ícone do Glaux" >}}

## O diferencial: tudo roda no seu PC

Essa é a parte que eu mais gosto. O Glaux **não manda nada pra internet**. Nenhum áudio, nenhum texto, nada. O reconhecimento de voz e a tradução rodam direto no seu computador. Ou seja:

- **Privacidade**: aquela reunião com informação sigilosa da empresa não vai parar no servidor de ninguém.
- **Sem mensalidade**: comprou, é seu. Nada de assinatura, nada de chave de API, nada de "você atingiu o limite de minutos do mês".
- **Funciona sem internet**: depois de instalado, pode até desligar o Wi-Fi que ele continua funcionando (mas aí a reunião não vai funcionar né hehe).
- **Não precisa de PC gamer**: roda no processador, sem placa de vídeo. Qualquer PC razoavelmente recente dá conta.

## Os botõezinhos da janela

- **Botão de pausar**, pra quando você não quer legenda naquele momento.
- **Aumentar e diminuir a fonte** com os botões `A+` e `A-`.
- **Mostrar ou esconder o texto original**, se você só quer o português.
- **Salvar a conversa** num arquivo de texto, com o horário de cada frase. Virou minha ata de reunião automática.

E tem uma coisa que ele faz sozinho, sem botão nenhum: **ignora música e barulho**, então não fica inventando legenda quando toca aquela musiquinha de espera.

## Como a corujinha entende o que tão falando

Pra quem curte a parte técnica: o Glaux é feito em **Python**. O áudio é capturado direto da saída do Windows (o que vai pros seus fones ou caixinhas), aí ele corta o áudio nas pausas da fala e manda cada frase pro **Whisper** (o modelo de reconhecimento de voz da OpenAI) transformar em texto. Depois o texto vai pros modelos de tradução **OPUS-MT**, da Universidade de Helsinque, que traduzem pro português **do Brasil** (nada de "ecrã" e "rato" aqui).

Não é um ChatGPT da vida, são redes neurais pequenas e especializadas, e é justamente por isso que elas conseguem rodar em tempo real num processador comum.

E teve umas pegadinhas no caminho também. A melhor: quando tem uma musiquinha de fundo, o Whisper às vezes "ouve" frases que ninguém falou e fica repetindo a mesma coisa em loop. Teve que entrar um detector de voz antes, só pra ter certeza que é gente falando mesmo. E quando alguém faz uma pausa no meio da frase, ele junta os dois pedaços e traduz de novo como uma frase só, senão a tradução ficava toda quebrada.

E como os últimos projetos, esse também foi feito em boa parte com o Cláudio Códigos.

## Quero comprar!

O Glaux tá à venda na Hotmart, e você recebe o instalador e um guia em PDF com o passo a passo da instalação e dos primeiros passos.

**[🦉 Quero o Glaux!](https://go.hotmart.com/Q108814495O)**

Já decidiu e quer pular direto pro pagamento? [Vai por aqui](https://go.hotmart.com/Q108814495O?dp=1).

Funciona no Windows 10 e no Windows 11.

## Quer ganhar uma grana divulgando?

Se você tem um canal, um perfil, um grupo, ou só conhece muita gente que sofre com reunião em inglês, dá pra se tornar **afiliado** do Glaux na Hotmart. Funciona assim: você pega o seu link de afiliado, divulga onde quiser, e **a cada venda feita pelo seu link você ganha uma comissão**. Não precisa ter produto, não precisa dar suporte, não precisa fazer nada além de indicar. A Hotmart cuida do pagamento e do repasse.

**[🤝 Quero ser afiliado](https://affiliate.hotmart.com/affiliate-recruiting/view/1107G108814516)**

Dúvidas e sugestões são muito bem-vindas. E bora parar de concordar com a cabeça em reunião sem entender nada.
