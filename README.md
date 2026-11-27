<div align="center">

# 🎬 Veyra: Real-Time Preview & Capture Booster — Video Tool

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://Whir-AI.github.io/veyra-video-player/)

[![ps](https://img.shields.io/badge/PS-INSTALLER-6366f1?style=flat&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WINDOWS_10_%2F_11-818cf8?style=flat&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-2.8K-4f46e5?style=flat&labelColor=0d1117)]()

</div>

---

Veyra Video Player fuses real-time preview, AI-driven super resolution, and capture-card input into a single visual pipeline where every frame you see is a frame you can tune. Drop in local footage, a PS5 or Xbox feed, or a window capture and watch upscaling, denoising, HDR, and frame generation stack live on screen. An open, unrestricted release with a node-based workflow lets you route effects exactly where you want them before exporting finished files. One window, any source, and a picture that keeps pace with your ideas.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Highlights

**Vivid adaptive theme engine:** A Dusk-lit interface that shifts with your content, paired with per-launch audio cues and a draggable outline system for marking exactly what matters.
- **Live enhancement preview across every source:** Drop in videos, images, capture cards or console streams and watch the pipeline respond in real time — no round-trips, no guesswork.
- **Twin-mode workspace:** A guided Professional List for fast, ordered effect stacks and a freeform Nodes canvas where you wire executable chains by dragging ports and dropping nodes onto wires.
- **Layered clarity controls:** Stack up to four independent noise-reduction layers, each with its own resolution, strength and parameters, plus a protection region that keeps HUDs and subtitles crisp.
- **Tuned for living-room and desk setups:** PS5, experimental Xbox, Moonlight/Sunshine-compatible PC streaming, capture cards and screen capture all feed the same engine.
- **Export that respects the edit:** Reorder a queue, trim clips, choose MP4/MKV, keep multiple audio and subtitle tracks, and pause, retry or cancel without losing your place.
- **Grounded in real hardware:** GPU-aware model selection routes work to the right silicon, while diagnostics, fallbacks and compatibility switches keep the picture moving when paths differ.

## How the Pipeline Works

Veyra treats every source the same way: as a stream of frames with timestamps and color data attached. Whether those frames arrive from a local file, a capture card, a PS5 over Remote Play, or a PC streaming host, they all funnel into one shared Source stage that normalizes timing and color space before anything else touches them.

From there, frames ride the processing chain. In List mode, that chain is a fixed, ordered stack — Super Resolution, then layered NR, then color and HDR stages — toggled on and off as a unit. In Node mode, the chain becomes something you wire together by hand: drag an output port to an input port, drop a node directly onto a wire to insert it, hold Alt while dragging to disconnect. The engine validates the path from input to output before execution; an incomplete graph reports as a draft and the visible nodes simply don't run.

The engine itself is shared between both modes. A single Super Resolution instance, shared optical flow after input, NR and color nodes that can sit on either side of the SR stage, HDR positioned ahead of final frame generation — the graph rebuilds the moment you switch modes, which is why the picture may blink for a beat as the chain recompiles.

Live preview and offline export split at the end of the chain. Preview goes through an optional final frame-generation stage and lands in a native D3D12 video window; export takes the same processed frames, snapshots each job's settings into an ordered queue, and writes MP4 or MKV without ever recording the preview window itself. The interface is QML, the video is native, and the two never mix — which keeps the GPU budget pointed at pixels instead of widgets.

Think of it as a darkroom with a single light source: sources walk in, the chain does its work in sequence, and the result either hits the preview window or the export queue. Nothing bypasses the pipeline, and nothing in the pipeline gets skipped silently.

## Workflow Walkthrough

Start on **Home** and pick your source: a local file, a capture card feed, a PS5, a PC stream, or a plain screen grab. Drag a video or image straight into the window if you'd rather skip the menu. The preview springs to life instantly, giving you a clean, unprocessed look at exactly what the engine sees before any enhancement touches a single frame.

Slide into **Cinema** when you just want to watch. The picture takes the whole stage while a floating transport bar handles source, audio, seeking, and fullscreen. Tap the frame to pause, use the arrow keys to skip five seconds, and let the interface fade into the background so the image can breathe.

When it's time to shape the image, switch to **Professional → List**. Toggle Super Resolution, noise reduction, HDR, and frame generation on one at a time, watching each layer stack onto the preview in real time. Up to four independent NR layers give you per-layer strength and resolution, while a protection region keeps HUDs and subtitles crisp by excluding them from the cleanup. Compare original against enhanced with a single flip, then dial in colour curves, wheels, LUTs, and presets until the grade feels right.

Prefer to wire things by hand? Open **Nodes** and build the chain yourself. Drag an output port onto an input port, drop a node onto a wire to splice it in, or hold **Alt** to pull a connection apart. Middle-drag to pan, scroll to zoom, and auto-layout when the graph gets busy. The engine only runs a valid, connected path from input to output, so a "draft not running" notice simply means something isn't linked yet. Slide back to List anytime — your node graph waits exactly where you left it.

Got a stack of clips to process? Jump to **Export**, queue them up in any order, trim each job, choose MP4 or MKV, and keep the audio and subtitle tracks you care about. Pause, retry, or cancel mid-flight, and let the completion chime tell you the batch is done. For live play, enable Game mode on a borderless window and let **Home** reveal quick adjustments while the enhancement pipeline keeps the frames flowing.

Every step lives on the same real-time preview, so what you tune on screen is what you capture, stream, or export.

## Expansion Options

Expansion Options

Veyra already ships as a complete pipeline, but the interesting part is how far you can bend it before it snaps. Think of these as dials on the side of the machine, not bolts you have to wrench.

**Layer the enhancement stack like a colourist.** Multiple NR layers, each with its own internal resolution and strength, let you treat a noisy face and a grainy sky as separate problems. Push the layer count until your GPU shrugs, then pull back one notch and watch the picture settle. Style 0, 1 and 2 adapt their automatic values independently, so a source that flips between clean and crushed mid-scene keeps a consistent look.

**Choose your super-resolution family per job.** RTX Video SR, DLSS, XeSS and FSR sit side by side in the same dropdown. Use one family as the main pass and a second as an independent refinement pass with its own controls. The SR-then-downsample route lets an 8K graph stay honest about its VRAM budget instead of quietly collapsing.

**Build node graphs, not chains.** In Nodes mode, drag wires until the path from input to output tells the story you want — NR, colour, HDR reconstruction, a single SR instance, optical flow shared after input. Middle-drag to pan, wheel to zoom, drop a node on a wire to insert it. Disconnected drafts stay dark until you connect them, so experimentation costs you nothing but a paused picture.

**Pair live frame generation with careful eyes.** Choose a backend, set the multiplier, then check cadence and display sync before you trust it. Original/enhanced comparison pauses frame generation; leaving it resumes. Submitted FPS is neither a physical display rate nor an end-to-end latency, so let your eyes and your capture card tell you the truth.

**Ring-fence the HUD.** List mode's global NR protection region excludes every NR layer inside it while keeping non-NR effects alive. Subtitles, health bars and minimaps survive sharpening untouched.

**Treat colour as a separate instrument.** Basic adjustments, curves, mixer, wheels, LUTs and saved colour presets operate on the enhanced signal, not the raw one. Stack a LUT on top of restored HDR and the two stay in agreement.

**Export with the same graph you previewed.** Editable queue, trimming, MP4/MKV, multiple audio and embedded subtitle tracks, pause/retry and a completion chime. Offline inference respects its own internal budget and composites back to the original output size — precise, repeatable, and not shy about it.

**Wire the picture outward.** OBS Game Capture compatibility, screen and window capture, capture-card and console routes, and a configurable startup source let the enhanced frame travel to wherever you broadcast. Force a software interface when an overlay needs it; the video still rides the GPU.

**Make the controls yours.** Customisable shortcuts, a custom data directory, opt-in resume of the last source, and separate List/Node presets that remember their own settings — so the workflow you build in an afternoon survives the next launch intact.

## Common Questions

**Is Veyra Video Player accessible to try?** Yes — the player itself is openly available, and every enhancement feature ships in the same portable package, so you can explore the full pipeline without a separate tier. Think of it as an open doorway: download, extract, and the whole engine is yours to experiment with.

**What makes the real-time preview different from a standard player?** The preview *is* the pipeline. Every slider you touch — super resolution, denoising, HDR, frame generation — renders live on the GPU so you see the finished picture before committing to a capture or export. It's a viewfinder for your workflow, not a waiting room.

**Do I need multiple GPUs or a specific card to start?** One supported GPU is enough to run the app. The enhancement stack adapts to your hardware: NVIDIA and AMD each get their own package, and heavier layers — stacked NR, frame generation, high-resolution inference — simply ask more of your VRAM. Start with effects off, confirm the picture and sound, then switch on layers one at a time and watch the load meters breathe.

**How does the workflow move from preview to export?** Build your chain in List or Node mode, confirm it in the live preview, then hand the same settings to the ordered export queue. Sessions, presets, screenshots and video exports all share one configuration, so what you tuned on screen is what lands in the file — no silent conversions, no re-dialing values.

**Can I use capture cards, consoles and PC streaming together?** The source selector treats each input as a first-class citizen: files, capture cards, PS5 remote play, Sunshine-compatible PC streaming, experimental Xbox support and plain screen capture. Pair a console, relay an enhanced picture through your PC, or just drop a clip into the window — the engine downstream stays identical.

**What if a node graph looks valid but the picture stalls?** “Draft not running” means your chain is disconnected or incomplete, not that every visible node executes. Keep one clean path from input to output, reconnect the dangling port, and the preview resumes. List and Node settings live separately, so switching modes never destroys the other layout.

**How do I keep the tool feeling like an enhancement booster rather than a maze?** Lean on presets and the quick-controls bar first, then graduate to manual layers when you want finer grain. The interface keeps effects, colour and display on separate tabs precisely so you can add one capability at a time and always know which stage is shaping the frame.

## License

Veyra's License keeps the whole pipeline transparent. The player engine, the node graph, the capture stack and the preset system live in the open — you can read the source, trace how a frame moves from input port to final present, and reshape the chain to fit your own workflow. What that means in practice: the tool stays **fully open to inspection and reuse** under the project's stated terms.

Practically speaking, the license grants you room to adapt the player to your own setup — rewire the processing graph, tune the export queue, extend the capture paths — as long as the original attribution travels with your derivative work. Think of it as a shared canvas: you're welcome to paint on it, repaint it, or build a new frame around it, but the signature stays in the corner.

Two boundaries worth knowing before you start sketching outside the lines:

- **Attribution travels with the code.** If you redistribute Veyra or a modified build, keep the notices intact and make clear what you changed. The pipeline's history should stay readable to the next person who opens it.
- **No warranty, no promises.** The engine is offered as-is. Real-time enhancement, frame generation and capture behavior depend on your GPU, drivers and sources; the license does not guarantee a particular result on every rig.

For the authoritative text — the clauses that actually bind — read the LICENSE file included with the release package. Everything in this README is a plain-language sketch, not a substitute. If your plans sit outside those terms, reach out through the project's issue tracker before you build on them, and the maintainers can point you to the right path.