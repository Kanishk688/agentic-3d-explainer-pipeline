# Agentic 3D Explainer Pipeline

**I make 3D science and tech explainer videos by directing an AI coding agent that builds every scene as code.
This is not text-to-video.**

<p align="center">
  <img src="assets/hero.gif" width="300" alt="Clips from finished explainer reels">
</p>

<p align="center">
  <b>Live work:</b> <a href="https://www.instagram.com/unseen.3d/">instagram.com/unseen.3d</a>
</p>

> This repository documents the **method**: how the pipeline works, why it is built this way, and the rules that keep quality consistent.
> The production code, prompts and agent instructions are private.

---

## The problem

Text-to-video models are fast, but explainer content keeps hitting the same limits:

| Need | Text-to-video | This pipeline |
|---|---|---|
| Scientifically correct visuals | Physics and anatomy drift, objects morph | Every object, path and scale is defined in code |
| Visual changes exactly on the spoken word | No timing control | Cuts and animations are driven by word-level timestamps |
| Same object and look across 30+ shots | Inconsistent between generations | One scene, one model, one camera system |
| Fix one shot without redoing the rest | Regenerate and hope | Edit one value, re-render that part only |
| Labels, numbers, HUD that stay readable | Garbled text | Real text layer pinned to 3D positions |

## The approach

An AI coding agent (Claude Code) writes and runs the code that builds each 3D scene: geometry, materials, lighting, camera path and animation.
The video is **rendered** from that code, not generated. I design the pipeline, write and direct the story, set the look, and run quality control at every stage.

```mermaid
flowchart TB
    subgraph PLAN["PLAN"]
        direction LR
        A[1. Topic & hook] --> B[2. Script + fact ledger] --> C[3. Storyboard]
    end
    subgraph BUILD["BUILD"]
        direction LR
        D[4. Voice-over + word timestamps] --> E[5. 3D scenes built as code] --> F[6. Captions, labels, HUD] --> G[7. Sound design + mix]
    end
    subgraph SHIP["SHIP"]
        direction LR
        H[8. QA on a real phone] --> I[9. Release + review] --> J[(Rulebook: lessons feed the next video)]
    end
    PLAN --> BUILD --> SHIP
```

| Stage | What happens | Gate to move on |
|---|---|---|
| 1. Topic & hook | A question a normal viewer would actually ask; the payoff visual is decided first | Frame 1 must be readable in one second on a phone |
| 2. Script + fact ledger | Short, plain spoken sentences; every claim is backed by a written source | No claim without a source; every new term is explained in the same sentence |
| 3. Storyboard | Each spoken phrase is assigned its own visual beat | No beat without a visual, no visual without a reason |
| 4. Voice-over | AI voice from a native-script text with delivery tags; speech-to-text gives per-word timestamps | Pronunciation verified against a transcript; short test lines before the full take |
| 5. 3D scenes | Agent builds scenes in code (three.js real-time 3D, or Python-scripted Blender for heavier shots), one part at a time in timeline order | Preview frames reviewed before the full render |
| 6. Overlay | Karaoke captions, labels pinned to 3D anchor points, gauges and counters | Text never covers the subject; readable at phone size |
| 7. Sound | Music bed, sound effects on the action, voice ducking, loudness to platform target | Voice clearly audible over music on phone speakers |
| 8. QA | Full-length review on the phone, not thumbnails | Contact points, scale, place and timing all read correctly |
| 9. Release + review | Retention, skip rate and shares are compared across releases | Every failure is written down as a rule (see below) |

## Say = Show: visuals locked to the voice

Each phrase gets its own visual beat, timed to the word.

<p align="center">
  <img src="assets/say-equals-show.jpg" width="100%" alt="Four frames: helmet highlighted, six cameras numbered, camera coverage cones, video on the visor">
</p>

| Spoken line (translated) | What appears on that word |
|---|---|
| "…it's because of its **helmet**" | Helmet ring-highlighted on the jet |
| "**cameras** are fitted…" | Six infrared cameras appear and number themselves |
| "…they look **in every direction**" | Coverage cones sweep around the aircraft |
| "…the **video shows on the visor**" | Camera cuts to the pilot's visor |

## The rulebook: lessons that became rules

Every release is reviewed. Whenever something fails, the fix becomes a written rule that the next production follows. Some of them:

| What went wrong | Rule now |
|---|---|
| Viewers dropped off during a slow build-up | The payoff visual comes first; explanation follows |
| A held, static shot read as "boring" | The camera is always moving; no static shot over ~1.5 s |
| Long videos lost viewers halfway | 30–40 s target, a visual jolt every 5–7 s |
| Words without a matching visual felt like a slideshow | Every spoken phrase gets its own clear, uncropped visual |
| Hindi written in Roman script was mispronounced by TTS | Voice text is always written in native script, then checked with a transcript |
| Whispered lines disappeared on phone speakers | No whispered lines; final mix is checked on a real phone |
| Bass-heavy music vanished on phones | Music is mixed for small speakers, not studio monitors |
| A dark, unclear opening frame | Opening frame is bright with one clear subject |
| A factually shaky claim | Fact ledger with sources before any script is locked |
| Stylised human characters looked fake | Faces only after a realism test passes; otherwise show hands, silhouettes or objects |

## Who does what

| Me | The AI agent |
|---|---|
| Topic selection, hook and story | Writes and runs the 3D scene code |
| Script, fact-checking and sources | Builds the overlay and caption layer |
| Art direction: look, colour, camera language | Runs renders, encodes and audio processing |
| Storyboard and beat timing | Builds each part against one shared, locked timeline |
| Quality control and final approval | Applies fixes I specify |
| Designing and improving the pipeline and rulebook | Follows the rulebook on every build |

## Tools

| Area | Tools |
|---|---|
| AI agent / orchestration | Claude Code (agents, skills, parallel sub-agents) |
| 3D | three.js (real-time), Blender (Python-scripted) |
| Composition & render | HyperFrames (HTML/GSAP → video), FFmpeg |
| Voice & music | ElevenLabs (voice-over, music, SFX) |
| Timing | Whisper word-level alignment |
| QA | Phone playback, frame-level review, platform analytics |

## Selected frames

<p align="center">
  <img src="assets/showcase-grid.jpg" width="100%" alt="Frames from explainer reels: supersonic missile, rocket launch, laser and aircraft, jet camera system, foam chemistry, electric motor, EV energy flow">
</p>

---

**Contact:** Kanishk Verma · Portfolio: [kannisshk.pages.dev](https://kannisshk.pages.dev) · Live work: [instagram.com/unseen.3d](https://www.instagram.com/unseen.3d/)
