<div align="center">

<img src="banner.svg" alt="TECH SIDE QUEST. Small models. Massive possibilities. Experiments 001 Mirage Playground, 002 Mirage Traffic Monitor, 003 Project Echo, 004 Project Perspective, 005 Project Phantom." width="100%">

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
| **005** | **[PROJECT PHANTOM](https://github.com/Tech-Side-Quest/phantom)** | *Control what you hear.* Audio-visual target speaker extraction: it reads each person's lips to pull their voice out of overlapping speech, then gives every speaker their own channel to turn up, mute or solo. | Falcon · YuNet · MediaPipe · WeSpeaker | MIT code; model weights keep their own licences |

## ▌ Latest: 005 · PROJECT PHANTOM

**[github.com/Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)** · `v0.1.0 · EXPERIMENTAL` · MIT

- **Audio-visual target speaker extraction.** Faces in the video tell the model whose voice to isolate.
- **Per-speaker volume and isolation.** Each detected speaker gets a fader, mute and solo; click a face to hear only that person, then export WAV or MP4.
- **51.1 MB of core model weights**, downloaded from official sources and checked by SHA-256.
- **Completely local inference.** After the one-time model download: no cloud, no account, no telemetry.
- **Offline processing is the main mode:** upload a video, process it, then mix. **Live Studio** (camera + mic) is experimental, about 1.1–1.2 s behind on Apple Silicon and not real-time on a CPU.

| Platform | Status |
|---|---|
| macOS · Apple Silicon | **Tested** on an M4 (MPS and CPU) |
| Windows · CPU | **Experimental:** real models pass in CI on GitHub-hosted runners; not yet confirmed on a physical PC |
| Linux · CPU | **Experimental:** real models pass in CI on GitHub-hosted runners; not yet confirmed on a physical PC |
| NVIDIA CUDA | **Untested:** help wanted |

Application code is MIT. Each model keeps its own licence (Falcon Apache-2.0, YuNet MIT, MediaPipe Apache-2.0, WeSpeaker CC BY 4.0), listed in [THIRD_PARTY_NOTICES](https://github.com/Tech-Side-Quest/phantom/blob/main/THIRD_PARTY_NOTICES.md).

**Install:** [macOS](https://github.com/Tech-Side-Quest/phantom/blob/main/docs/INSTALL_MACOS.md) · [Windows](https://github.com/Tech-Side-Quest/phantom/blob/main/docs/INSTALL_WINDOWS.md) · [Linux](https://github.com/Tech-Side-Quest/phantom/blob/main/docs/INSTALL_LINUX.md) · [Hardware compatibility](https://github.com/Tech-Side-Quest/phantom/blob/main/docs/HARDWARE_COMPATIBILITY.md)

**Contribute:** real-hardware reports are the most useful help: [good first issues](https://github.com/Tech-Side-Quest/phantom/issues?q=is%3Aopen+label%3A%22good+first+issue%22) · [help wanted](https://github.com/Tech-Side-Quest/phantom/issues?q=is%3Aopen+label%3A%22help+wanted%22) · [hardware report](https://github.com/Tech-Side-Quest/phantom/issues/new?template=hardware_report.yml)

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

PROJECT PERSPECTIVE keeps these in `scripts/`: `./scripts/setup.sh && ./scripts/start.sh`.

PROJECT PHANTOM uses cross-platform Python scripts (macOS, Windows, Linux):

```sh
git clone https://github.com/Tech-Side-Quest/phantom.git
cd phantom
python3 scripts/setup.py          # Windows: py scripts\setup.py
python3 scripts/start.py --open   # Windows: py scripts\start.py --open
```
 Each README lists the exact requirements, known limitations and test commands.

---

<div align="center">

**Watch the experiment. Explore the code. Build something cooler.**

<sub>Banner type: Space Grotesk and IBM Plex Mono (SIL OFL 1.1)</sub>

</div>
