[简体中文](README.md) | English

<div align="center">
  <img src="assets/18-h3-cover-wide.jpg" alt="ModStackX local H3 audio-video: runs on 8GB VRAM, 1344×768 5-second video, pi 2-step preview in about 4–5 minutes" width="880">
</div>

# ModStackX — Local AI Creation Workbench

> **One platform for all your image, audio and video generation.**
> **No complex node graphs — just type in chat to generate. No learning curve, no setup, no hunting for models: open it, talk, and create.**

Create images, videos, voice and presentations from a single chat box — all in one app, running locally so your data stays on your machine.

---

## What is it

**ModStackX is a local AI creation workbench**: open the app and you get a chat box. Say "draw me a picture of…", "make a 5-second video with sound", "voice this script", or "turn this document into slides" — the software runs locally and returns the result right in the conversation.

- **One platform for everything**: text-to-image / image-to-image / image editing / background removal / upscaling / object removal, text-to-video / image-to-video / short-drama filmmaking / video production, text-to-speech / voice cloning / transcription, document parsing / PPT Agent — all in one app.
- **No complex node graphs**: no ComfyUI workflows, no node wiring, no parameter tuning, no pile of plugins to install; common capabilities are invoked automatically from chat.
- **Conversation-first generation**: describe what you want, get the result directly in the chat, then keep refining — edit images, adjust videos, change voices, or ask follow-up questions.

**Install & setup**: runnable models and runtime can be configured for your GPU and RAM, with usage documentation, a runnable-model list and license files; remote setup help is available.

## What it can do

- **Chat-first**: common features are invoked automatically in chat — no need to learn ComfyUI, workflows or parameters
- **AI images**: text-to-image, image-to-image, image editing, background removal, upscaling, object removal
- **AI video**: text-to-video / image-to-video; short-drama filmmaking, video production; joint audio-video generation
- **Voice**: text-to-speech, voice cloning, speech-to-text
- **Documents & presentations**: document parsing, PPT Agent
- **Mobile access**: scan to connect from Feishu / DingTalk / WeCom (network required)
- **Local & private**: core creation runs locally; data stays on your machine; no per-use fees, no mandatory subscription

> Note: feature-market installs/updates and app updates require network access and sign-in (optional). Common features are preinstalled (PPT Agent / Video Producer / image editing, etc.).

## Local benchmark: H3 audio-video (runs on 8GB VRAM)

<div align="center">
  <img src="assets/17-h3-cover-portrait.jpg" alt="Local H3 audio-video generation, unlimited generations" width="420">
</div>

- **Test machine**: RTX 5060 8GB laptop
- **H3 Turbo (pi-H3) 2-step preview**: 1344×768 / 5-second video in about **4–5 minutes** (4-step / image-to-video is slower, about 5–10 minutes)
- Audio and video generated together, runs locally, unlimited generations, no per-use fees; 32GB RAM is the minimum for H3 video

## Real software interface

Screenshots from the actual app running on this machine (not mockups):

<img src="assets/14-ui-grid.jpg" alt="ModStackX real software interface: text-to-image / text-to-video / voice cloning / short-drama filmmaking" width="880">

## Real local outputs

<table>
  <tr>
    <td align="center"><img src="assets/08-penguin.jpg" alt="Local output sample: penguin" width="360"><br>Generated locally · text-to-image sample</td>
    <td align="center"><img src="assets/09-landscape.jpg" alt="Local output sample: landscape" width="360"><br>Generated locally · landscape sample</td>
  </tr>
</table>

- [Watch a 5-second locally generated sample video with audio](assets/demo-5s.mp4) (real output)
- All sample images and videos are generated locally by the software; speed varies by GPU — see the benchmark table below.

## Why skip the setup

| Doing it yourself | Ready out of the box |
|---|---|
| Install environments, dependencies, debug errors | Models + runtime configured for your GPU |
| Hunt for models, download tens of GB | Models preinstalled and ready |
| Learn workflows, wire nodes, tune parameters | Open it and chat — describe what you want |
| VRAM too small / version mismatch | Models chosen to fit your hardware; remote setup help available |

## Benchmark reference (RTX 50-series laptops)

| Test machine (laptop) | VRAM / RAM | Representative capability (measured) |
|---|---|---|
| RTX 5060 Laptop | 8GB / 32GB | Z-Image up to 2048; H3 pi 2-step preview 1344×768/5s in about 4–5 min (4-step / image-to-video about 5–10 min); Tela 1344×768/10s about 15–23 min |
| RTX 5070 Laptop | 12GB / 32GB | H3 Turbo 5s about 2–3 min; Tela 15s about 15–23 min; Z-Image up to 2560 |
| RTX 5070 Ti Laptop | 12GB / 32GB | H3 Turbo 5s about 2–3 min; Tela 15s about 13–19 min; Z-Image up to 2560 |
| RTX 5080 Laptop | 16GB / 32GB | H3 Turbo 1344×768/5s about 2–3 min; Tela 15s about 10 min; Z-Image up to 2560 |
| RTX 5090 Laptop | 24GB / 64GB | H3 Turbo 1344×768/5s about 1.5–2.5 min; Tela 15s about 9.5 min; Z-Image up to 2560 |

<img src="assets/02-specs.jpg" alt="Measured configuration table" width="620">

> In the configuration image, the 5060 H3 entry is the 4-step / image-to-video profile (about 5–10 min); pi 2-step preview measured around 4–5 min.
> Desktop cards of the same model / other RAM tiers were not individually tested — ask first. Mac is Apple Silicon only (no Mac 24GB test data in this batch — ask first).
> "Runnable" means the model passes the software's RAM/VRAM threshold; it does not guarantee smooth playback or maximum quality. Actual performance depends on your machine.
> H3 Turbo is capped at 124 frames; 32GB RAM is the minimum for H3 video — avoid running heavy apps while generating video.

## Who it is for (and not for)

**Good for**: Windows users with an NVIDIA GPU who want to generate images / videos / voice / PPT with AI, without fighting environments, models, workflows or node graphs.

**Not for**: machines without an NVIDIA GPU / low-spec machines; people looking for unlimited cloud compute or fully phone-only generation.

## Install & setup

- App installer + runtime + models selected for your machine + usage guide
- Runnable-model list + license files
- Remote setup help if you need it
- Free software upgrades and ongoing updates

## Get & support

<!-- TODO: replace with Xianyu listing link / official website / contact when available -->
- Xianyu (Goofish): search **ModStackX** (findable once listed)
- Other questions: open an Issue in this repository

## Disclaimer

- This repository is a product showcase page and **contains no source code or model weights**.
- Product images / videos are real samples generated locally by the software; speed varies by GPU.
- Do not use for illegal activity, infringement, disinformation, or non-consensual face/voice synthesis.
- Third-party open-source components and models are owned by their respective rightsholders; see the license files shipped with the product.
- © ModStackX. All rights reserved.
