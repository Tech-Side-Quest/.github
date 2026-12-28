<div align="center">

<img src="banner.svg" alt="TECH SIDE QUEST. Small models. Massive possibilities. Experiments 001 Mirage Playground, 002 Mirage Traffic Monitor, 003 Project Echo, 004 Project Perspective, 005 Project Phantom, 007 Project X-Ray (latest)." width="100%">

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
| **003** | **[PROJECT ECHO](https://github.com/Tech-Side-Quest/project-echo)** | A local desk agent that watches, remembers and alerts. It remembers your objects, says where it last saw them, and answers by voice in English or Hinglish. Discord alerts are optional. A publicly available experimental project. | Mirage · Whistle · Needle | MIT code; model weights keep their own licences |
| **004** | **[PROJECT PERSPECTIVE](https://github.com/Tech-Side-Quest/project-perspective)** | Can you change the camera after taking a single photo? Four versions answer it side by side: a depth mesh with LaMa, refined geometry, mask-constrained Stable Diffusion inpainting, and Apple SHARP 3D Gaussians. Each is measured on real held-out views, including where it does not win. | Depth Anything V2 · LaMa · SD · SHARP | MIT code; weights keep their own licences (SHARP: research use only) |
| **005** | **[PROJECT PHANTOM](https://github.com/Tech-Side-Quest/phantom)** | *Control what you hear.* Audio-visual target speaker extraction: it reads each person's lips to pull their voice out of overlapping speech, then gives every speaker their own channel to turn up, mute or solo. | Falcon · YuNet · MediaPipe · WeSpeaker | MIT code; model weights keep their own licences |
| **007** | **[PROJECT X-RAY](https://github.com/Tech-Side-Quest/x-ray)** | Removes people from videos using information already captured in other frames. Every output pixel records where it came from; places no frame ever showed are left unresolved, not invented. Experimental: results depend heavily on the footage. | SAM 2.1 · SIFT + MAGSAC (no neural network in the reconstruction) | MIT code; model weights keep their own licences (Apache-2.0) |

<sub>**006 · Programmable Attention** shipped as updates to existing experiments: [PHANTOM v0.2.0](https://github.com/Tech-Side-Quest/phantom/releases/tag/v0.2.0) and [ECHO v0.2.0](https://github.com/Tech-Side-Quest/project-echo/releases/tag/v0.2.0).</sub>

## ▌ Latest: 007 · PROJECT X-RAY

**[github.com/Tech-Side-Quest/x-ray](https://github.com/Tech-Side-Quest/x-ray)** · [`v0.1.0 · EXPERIMENTAL`](https://github.com/Tech-Side-Quest/x-ray/releases/tag/v0.1.0) · [MIT](https://github.com/Tech-Side-Quest/x-ray/blob/main/LICENSE) · [![CI](https://github.com/Tech-Side-Quest/x-ray/actions/workflows/ci.yml/badge.svg)](https://github.com/Tech-Side-Quest/x-ray/actions/workflows/ci.yml)

*Remove people from videos using information already captured in other frames.*

[![X-RAY on a synthetic scene where no single frame is clean: input · ground truth · masked temporal median · X-RAY](https://raw.githubusercontent.com/Tech-Side-Quest/x-ray/v0.1.0/docs/media/synthetic_s06_no_clean_frame.jpg)](https://github.com/Tech-Side-Quest/x-ray#demonstration-rights-cleared)
<sub>Procedurally generated test scene: input · ground truth · masked temporal median · X-RAY. No single frame is clean; every pixel comes from *some* other moment.</sub>

- **Local video object removal.** Click or box a person; SAM 2.1 small tracks the mask through the clip. Everything runs on your machine.
- **Temporal pixel recovery.** For each hidden pixel, X-RAY searches past *and* future frames, aligns them (SIFT + MAGSAC homographies) and copies back what the camera actually filmed. The reconstruction itself uses no neural network.
- **Clean plate reconstruction.** CLEAN PLATE fills whole regions from one verified, settled, empty moment of the clip, matched to the target frame's surface state.
- **Environmental restoration.** It can also undo a person's *impact* (cast shadows, dents, lingering marks), restored from clean moments, never generated. Still cameras only.
- **Pixel-level provenance.** Every output pixel carries a category, a source frame and a reliability score; click any pixel in the Reality Inspector to see where it came from. Generated pixels only appear if you choose a generative mode, and they are labelled GENERATED.

**In the EP.007 climbing demonstration**, selection used the **184 MB** SAM 2.1 small segmentation model, and the final tested reconstruction contained **zero generated background pixels**: all 12,725,076 reconstructed pixel-frames came from real observations at other moments of the clip. That footage is private and not published; these figures describe one run on one clip and are [reported, not reproducible](https://github.com/Tech-Side-Quest/x-ray/blob/main/docs/BENCHMARKS.md#8--ep007-demonstration-private-footage-reported-not-reproducible). They are not accuracy claims.

> **Experimental, and it performs differently depending on the footage.** Still cameras and people who keep moving work well. Parallax, dense crowds (10.9 % recovered on a temple crowd), dynamic backgrounds and people who never move do not. X-RAY does not see through people: if a spot was never visible, it can't be recovered honestly. Reliability scores are not calibrated probabilities. See [known limitations](https://github.com/Tech-Side-Quest/x-ray/blob/main/docs/KNOWN_LIMITATIONS.md).

| Platform | Status |
|---|---|
| macOS · Apple Silicon | **Tested** end to end on an M4 (16 GB) |
| Windows · Linux · macOS (CI) | **83 tests pass** on GitHub-hosted runners (CPU, no model weights). That is not a real-hardware test. |
| Windows / Linux / NVIDIA CUDA on real hardware | **Untested:** help wanted |

Application code is MIT. Models are downloaded at pinned revisions and checked by SHA-256, never redistributed: SAM 2.1 (required), Grounding DINO and LaMa (optional), all Apache-2.0. See [MODEL_LICENSES](https://github.com/Tech-Side-Quest/x-ray/blob/main/MODEL_LICENSES.md) and [THIRD_PARTY_NOTICES](https://github.com/Tech-Side-Quest/x-ray/blob/main/THIRD_PARTY_NOTICES.md).

**Install:** [installation guide](https://github.com/Tech-Side-Quest/x-ray/blob/main/docs/INSTALLATION.md) · [benchmarks](https://github.com/Tech-Side-Quest/x-ray/blob/main/docs/BENCHMARKS.md) · [troubleshooting](https://github.com/Tech-Side-Quest/x-ray/blob/main/docs/TROUBLESHOOTING.md)

**Contribute:** [good first issues](https://github.com/Tech-Side-Quest/x-ray/issues?q=is%3Aopen+label%3A%22good+first+issue%22) · [help wanted](https://github.com/Tech-Side-Quest/x-ray/issues?q=is%3Aopen+label%3A%22help+wanted%22) · [hardware report](https://github.com/Tech-Side-Quest/x-ray/issues/new?template=hardware_report.yml) · [reconstruction failure](https://github.com/Tech-Side-Quest/x-ray/issues/new?template=reconstruction_failure.yml)

## ▌ 005 · PROJECT PHANTOM

**[github.com/Tech-Side-Quest/phantom](https://github.com/Tech-Side-Quest/phantom)** · [`v0.2.0 · EXPERIMENTAL`](https://github.com/Tech-Side-Quest/phantom/releases/tag/v0.2.0) · MIT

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

PROJECT X-RAY works the same way:

```sh
git clone https://github.com/Tech-Side-Quest/x-ray.git
cd x-ray
python3 scripts/setup.py          # .venv + pinned packages + SAM 2.1 small (184 MB, SHA-256 checked) + dashboard
python3 scripts/start.py          # → http://127.0.0.1:8800
```

Each README lists the exact requirements, known limitations and test commands.

---

<div align="center">

**Watch the experiment. Explore the code. Build something cooler.**

<sub>Banner type: Space Grotesk and IBM Plex Mono (SIL OFL 1.1)</sub>

</div>
