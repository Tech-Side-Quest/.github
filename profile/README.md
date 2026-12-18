<div align="center">

<img src="banner.svg" alt="TECH SIDE QUEST. Small models. Massive possibilities. Experiments 001 Mirage Playground, 002 Mirage Traffic Monitor, 003 Project Echo, 004 Project Perspective." width="100%">

**Small models. Massive possibilities.**

`ON-DEVICE AI` · `PUBLIC CODE` · `HONEST NUMBERS`

</div>

---

Tech Side Quest builds small, hands-on experiments with on-device AI: models measured in megabytes, running on an ordinary laptop. Every experiment comes as a short video and a public repository you can run yourself.

## ▌ The experiments

| # | Experiment | What it does | Runs on | Licence |
|:---:|---|---|---|---|
| **001** | **[MIRAGE PLAYGROUND](https://github.com/Tech-Side-Quest/mirage-playground)** | A real-time vision AI dashboard for Cactus Compute's 22 MB Mirage model. It shows live detection, segmentation, OCR and relations from your webcam, with measured latency. | Mirage · CPU | MIT (open source) |
| **002** | **[MIRAGE TRAFFIC MONITOR](https://github.com/Tech-Side-Quest/mirage-traffic-monitor)** | Counts vehicles in your own traffic video: detection, class colours, tracking and line counting, with CSV/JSON export. Accuracy is unvalidated until you compare it with your own count. | Mirage · CPU | MIT (open source) |
| **003** | **[PROJECT ECHO](https://github.com/Tech-Side-Quest/project-echo)** | A local desk agent that watches, remembers and alerts. It remembers your objects, says where it last saw them, and answers by voice in English or Hinglish. Discord alerts are optional. A publicly available experimental project. | Mirage · Whistle · Needle | None yet: public source, all rights reserved |
| **004** | **[PROJECT PERSPECTIVE](https://github.com/Tech-Side-Quest/project-perspective)** | Can you change the camera after taking a single photo? Four versions answer it side by side: a depth mesh with LaMa, refined geometry, mask-constrained Stable Diffusion inpainting, and Apple SHARP 3D Gaussians. Each is measured on real held-out views, including where it does not win. | Depth Anything V2 · LaMa · SD · SHARP | MIT code; weights keep their own licences (SHARP: research use only) |

## ▌ How we build

- **Local first.** Inference runs on your machine. Each repository says exactly what, if anything, touches the network.
- **Measured, not claimed.** Benchmarks state the hardware, the conditions and the method. Anything unvalidated is labelled that way.
- **Mistakes left in.** Each README lists known limitations and real failure cases.
- **Upstream credit.** Models and engines are downloaded from their makers' official sources and keep their own licences. Each repository states the licence of its own code. Nothing here is an official product of the model authors.
- **No secrets in the repo.** No API keys are committed, and personal footage stays on your machine.

## ▌ Quick start

Every repository has a one-time setup script and a start script, and is tested on Apple Silicon:

```sh
git clone https://github.com/Tech-Side-Quest/<experiment>.git
cd <experiment>
./setup.sh && ./start.sh
```

PROJECT PERSPECTIVE keeps these in `scripts/`: `./scripts/setup.sh && ./scripts/start.sh`. Each README lists the exact requirements, known limitations and test commands.

---

<div align="center">

**Watch the experiment. Explore the code. Build something cooler.**

<sub>Banner type: Space Grotesk and IBM Plex Mono (SIL OFL 1.1)</sub>

</div>
