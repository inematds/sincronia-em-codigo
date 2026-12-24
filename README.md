# sincronia-em-codigo — Relógio único

[![Relógio único](guia/assets/banner.jpg)](https://inematds.github.io/sincronia-em-codigo/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Em vídeo feito com código, o problema mais comum é o descompasso: o som chega um pouco antes, o número na tela não bate com a animação, e cada episódio novo exige mexer em tudo de novo. Este kit junta três ideias que resolvem isso: **um relógio único** (uma lista de eventos com tempo, que a imagem, o contador e o som leem), **som feito em código** (batidas, estalos e pancadas gerados na hora, sem banco de efeitos) e **série trocando uma linha** (cada episódio é uma cópia do molde em que só um arquivo muda). Vem com uma demo pronta em HyperFrames. Para usar: Node.js e ffmpeg.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/sincronia-em-codigo/guia/**

## Começar

```bash
git clone https://github.com/inematds/sincronia-em-codigo.git
cd sincronia-em-codigo/exemplo
node ferramentas/som.mjs
npx --yes hyperframes@0.9.37 check
npx --yes hyperframes@0.9.37 render . -o renders/exemplo.mp4 --fps 30
```

## Quanto custa

Nada: o guia e o kit são gratuitos e de código aberto. Você precisa de um computador com Node.js, git e ffmpeg, que são grátis, e de internet para baixar as peças. Não há assinatura, crédito nem cobrança por uso.

- **📦 O que você usa:** O Node.js gera o som e cria os episódios, o ffmpeg ajusta o volume e o HyperFrames monta o vídeo. Tudo roda no seu computador, sem gastar IA.

## O que vem no kit

Este kit serve para fazer vídeos com código em que imagem, contador e som seguem a mesma lista de tempos, e para criar episódios novos a partir de um molde. Para isso, você recebe:

**As peças principais**

- **[Relógio único](relogio/relogio.js)**: guarda os eventos do vídeo numa lista e responde, em cada instante, quantos já passaram e qual vem depois.
- **[Ritmos e sorteio fixo](relogio/relogio.js)**: espalha as batidas em ritmo constante, acelerando ou freando, e repete o mesmo sorteio a cada vez.
- **[Sons feitos em código](som/sintese.mjs)**: gera sete sons, como batida, fatia, estalo, baque e plop, sem usar banco de efeitos.
- **[Mesa de mixagem](som/sintese.mjs)**: põe cada som no tempo e no lado certos, grava o áudio e ajusta o volume para rede social.
- **[Criador de episódios](serie/serie.mjs)**: copia o molde, troca só os dados do episódio e anota em que etapa ele está, de pendente a publicado.

**O que vem junto**

- **[Demo 100 batidas](exemplo)**: mostra uma grade que acende casa por casa, com contador e barra, num vídeo vertical de 20 segundos.
- **[Som da demo](exemplo/ferramentas/som.mjs)**: lê a mesma lista de tempos da imagem e põe uma batida de madeira em cada casa que acende.
- **[Planilha de episódios](serie/episodios.csv)**: traz quatro episódios de exemplo, com título, quantidade, cor e forma, para você trocar pelos seus.
- **[Ajustes da série](serie/serie.config.json)**: define qual pasta é o molde, onde os episódios são criados e o que fica fora da cópia.
- **[Copiador do kit](copiar-kit.mjs)**: leva o relógio e os sons para dentro de outro projeto seu de vídeo em HyperFrames, que faz vídeo com código.

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Escrever a lista de eventos do vídeo | `js/linha.js` com `batidas()` e `relogio()` | 🧠 você ou 🤖 agente |
| 2 | Desenhar a partir do tempo | `R.contar(t)`, `R.fase(t)`, `R.desde(t)` no seu `tela.js` | 🧠 / 🤖 |
| 3 | Gerar o som da mesma lista | `node ferramentas/som.mjs` | ⚙️ script |
| 4 | Pôr episódios na planilha | `serie/episodios.csv` | 🧠 você |
| 5 | Criar o episódio | `node serie/serie.mjs novo` | ⚙️ script |
| 6 | Render | `npx --yes hyperframes@0.9.37 render . -o renders/ep.mp4` | ⚙️ script |
| 7 | Aprovar e publicar | `node serie/serie.mjs status <slug> aprovado` | 🧠 você |

Levar para outro projeto: `node copiar-kit.mjs <pasta do projeto>`.

## O que tem aqui

| Peça | O que faz |
|---|---|
| `relogio/relogio.js` | A lista de eventos e as perguntas sobre o tempo (`contar`, `fase`, `ultimo`, `proximo`, `desde`, `entre`) |
| `som/sintese.mjs` | Sons em código (batida, fatia, estalo, baque, grão, molhado, plop), mixagem, WAV, −15 LUFS |
| `serie/serie.mjs` | Episódio por linha do CSV, com status |
| `exemplo/` | Demo "100 batidas" em HyperFrames |
| `copiar-kit.mjs` | Copia relógio e som para `<projeto>/kit/` |

Exemplo aplicado das três ideias: [reel-asmr-cortes](https://github.com/inematds/reel-asmr-cortes).

Licença MIT. Fontes (OFL) com a licença em `exemplo/fontes/`.
