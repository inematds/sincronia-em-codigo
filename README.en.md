# sincronia-em-codigo — One clock

[![One clock](guia/assets/banner-en.jpg)](https://inematds.github.io/sincronia-em-codigo/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

In video made with code, the most common problem is things getting out of sync: the sound arrives a little early, the number on screen does not match the animation, and each new episode requires changing everything all over again. This kit brings together three ideas that solve this: **one clock** (a list of timed events that the image, counter, and sound all read), **sound made with code** (beats, clicks, and thumps generated on the spot, with no sound effects library), and **a series changed by editing one line** (each episode is a copy of the template where only one file changes). It includes a ready-to-use HyperFrames demo. To use it: Node.js and ffmpeg.

## 📖 User guide

Complete guide (landing page + step-by-step instructions): **https://inematds.github.io/sincronia-em-codigo/guia/en/**

## Get started

```bash
git clone https://github.com/inematds/sincronia-em-codigo.git
cd sincronia-em-codigo/exemplo
node ferramentas/som.mjs
npx --yes hyperframes@0.9.37 check
npx --yes hyperframes@0.9.37 render . -o renders/exemplo.mp4 --fps 30
```

## How much it costs

Nothing: the guide and the kit are free and open source. You need a computer with Node.js, git, and ffmpeg, which are free, and an internet connection to download the pieces. There is no subscription, no credits, and no usage fees.

- **📦 What you use:** Node.js generates the sound and creates the episodes, ffmpeg adjusts the sound volume, and HyperFrames assembles the video. Everything runs on your computer, without using any AI.

## What’s in the kit

This kit helps you make videos with code in which the image, counter, and sound follow the same list of timed events, and create new episodes from a template. Here’s what you get:

**The main pieces**

- **[One clock](relogio/relogio.js)**: keeps the video's events in a list and tells you, at any moment, how many have passed and which one comes next.
- **[Rhythms and fixed randomness](relogio/relogio.js)**: spreads the beats out at a steady pace, speeding up or slowing down, and repeats the same random result every time.
- **[Sounds made with code](som/sintese.mjs)**: generates seven sounds, such as beat, slice, click, thud, and plop, without a sound effects library.
- **[Mixing desk](som/sintese.mjs)**: places each sound at the right time and on the right side, records the audio, and adjusts the volume for social media.
- **[Episode creator](serie/serie.mjs)**: copies the template, changes only the episode's data, and notes which stage it is in, from pending to published.

**What's included**

- **[100 beats demo](exemplo)**: shows a grid that lights up cell by cell, with a counter and a bar, in a 20-second vertical video.
- **[Demo sound](exemplo/ferramentas/som.mjs)**: reads the same list of timed events as the image and puts a wooden beat on each cell that lights up.
- **[Episode spreadsheet](serie/episodios.csv)**: comes with four sample episodes, with title, quantity, color, and shape, for you to replace with your own.
- **[Series settings](serie/serie.config.json)**: defines which folder is the template, where episodes are created, and what is left out of the copy.
- **[Kit copier](copiar-kit.mjs)**: brings the clock and the sounds into another HyperFrames video project of yours, a tool that makes video with code.

## The process, from start to finish

| # | Step | Command | Who |
|---|---|---|---|
| 1 | Write the video's event list | `js/linha.js` with `batidas()` and `relogio()` | 🧠 you or 🤖 agent |
| 2 | Draw based on time | `R.contar(t)`, `R.fase(t)`, `R.desde(t)` in your `tela.js` | 🧠 / 🤖 |
| 3 | Generate sound from the same list | `node ferramentas/som.mjs` | ⚙️ script |
| 4 | Add episodes to the spreadsheet | `serie/episodios.csv` | 🧠 you |
| 5 | Create the episode | `node serie/serie.mjs novo` | ⚙️ script |
| 6 | Render | `npx --yes hyperframes@0.9.37 render . -o renders/ep.mp4` | ⚙️ script |
| 7 | Approve and publish | `node serie/serie.mjs status <slug> aprovado` | 🧠 you |

Bring it to another project: `node copiar-kit.mjs <pasta do projeto>`.

## What's here

| Part | What it does |
|---|---|
| `relogio/relogio.js` | The event list and time queries (`contar`, `fase`, `ultimo`, `proximo`, `desde`, `entre`) |
| `som/sintese.mjs` | Sounds made with code (batida, fatia, estalo, baque, grão, molhado, plop), mixing, WAV, −15 LUFS |
| `serie/serie.mjs` | Episode per CSV row, with status |
| `exemplo/` | "100 beats" demo in HyperFrames |
| `copiar-kit.mjs` | Copies the clock and sound to `<projeto>/kit/` |

Applied example of the three ideas: [reel-asmr-cortes](https://github.com/inematds/reel-asmr-cortes).

MIT License. Fonts (OFL) with the license in `exemplo/fontes/`.