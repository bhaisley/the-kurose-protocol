# The Kurose Protocol

**[▶ Play in your browser](https://bhaisley.github.io/the-kurose-protocol/)** · Single player · Desktop keyboard · English voice and captions

The conductor counts 86 people aboard evacuation train E86. The rescue machine holding it counts **zero**.

![An armored tank confronts Gatebreaker in Shiba while the giant holds E86 beside the elevated line.](media/shiba.webp)

An emergency signal wakes the machines that built Tokyo and Yokohama. The Black Current has corrupted what they see. Pilot one transforming mech through three districts, break the damaged relays and give the machines a chance to finish the rescue.

## First deployment

Select **Shiba** and press **Enter**. Steer with **A / D** and hold **Space** to fire. The opening run teaches you to return a shot and counter a strike. You can start any district directly from the title.

**Watch the timing bar.** Gold gives you advance warning. Act when the cue turns cyan and reads **NOW**.

| Threat | Move |
| --- | --- |
| Reflect shot | Tap **C** to send the projectile back. |
| Parry strike | Tap **C**, then press **X** during the riposte window to drive your blade through the opening. |
| Dodge lance | Tap **Shift** on cyan. Point the dash with **A / D**. |
| Shockwave | Anchor as a tank or lift above it in jet form. |
| Arm sweep or missiles | Change altitude, break away or barrel roll across the attack. |

A locked relay can withstand sustained gunfire. Earn the opening, switch to skater and pour fire into the exposed system.

## Three districts, one machine

**01 · Shiba, Tokyo** — Punch through the armored column in tank form. Get close to Gatebreaker without losing sight of the train.

**02 · Shinjuku, Tokyo** — Carve between towers in hover skates, then turn beneath Veil Ray as it crosses the skyline.

![Looking up at Veil Ray from the Shinjuku tower district in skater form.](media/shinjuku.webp)

**03 · Minato Mirai, Yokohama** — Thread the airborne relay gates beside the illuminated wheel. Climb over the Regent, dive under a sweeping arm and shift into a ground attack.

![A jet approaches the clock wheel and sail-shaped hotel in futuristic Yokohama.](media/yokohama.webp)

![The jet climbs directly over the Regent as its arm begins a sweep.](media/jet.webp)

## Flight controls

Each approach features a single form. **All three unlock at giant contact.**

| Input | Action |
| --- | --- |
| **A / D** | Steer on the approach. Orbit while locked on. |
| **W / S** | Climb and dive on the flight approach. Close in or fall back in the arena. |
| **1 / 2 / 3** | Tank cannon, boost skater, jet fighter |
| **Q / Z** | Cycle forms forward or back |
| **R / F** | Climb or dive in jet combat |
| **Shift** | Dash or barrel roll |
| **Space** or left mouse | Hold to fire |
| **C** then **X** | Timed guard, then riposte after a successful parry |
| **E** | Spend a full Flux gauge on a burst |
| **Tab** | Toggle target lock in the arena |
| **Arrow keys** or right mouse drag | Turn the camera in the arena |

## Mission controls

| Input | Action |
| --- | --- |
| **← / →** or **1 / 2 / 3** | Select a district at the title |
| **Enter** | Deploy or continue |
| **Space / Esc** | Advance or skip an illustrated scene |
| **T** at the title | Replay the story |
| **H / O** at the title or while paused | View controls or open settings |
| **P** | Pause or resume |
| **R** after defeat or while paused | Retry from the last checkpoint |
| **T** while paused | Return to the title |
| **G** | Toggle fullscreen |
| **M / V** | Toggle sound or reduced motion |
| **B / I** | Toggle graphics quality or frame rate display |

## Browser notes

Use a current desktop browser with WebGL 2, WebAssembly and hardware acceleration enabled. Tested in Chrome on macOS. The first load downloads about **71 MB** and prepares the graphics shaders. Click the game or press Enter to enable browser audio. Press **B** for Performance mode if the action stutters. Adjust music, effects, voices, camera motion, captions and flight hints independently in **Settings**. Settings use local browser storage when available. Reloading returns to the title and resets the run.

This folder is a static Godot web build. To run a local copy, serve the folder over HTTP and open its root in your browser. Opening the HTML directly from disk will not load the game.

## Credits

Original game, city and machine designs. The illustrated scenes use original AI-generated artwork. The original score was generated locally in ComfyUI with [ACE Music](https://acemusic.ai) v1 Flash and [MiniMax Music3](https://huggingface.co/MiniMaxAI/MiniMax-Music3), then edited for play. English dialogue uses synthetic catalog voices from OpenAI Sound. The mechanical effects combine original synthesis with machine-generated foley from OpenAI Sound. No model weights are included.

[Godot 4.8 and third-party notices](licenses/GODOT_NOTICES.txt) · [Emscripten](licenses/Emscripten.txt) · [musl](licenses/musl.txt) · [Oxanium](licenses/Oxanium.txt) · [IBM Plex Mono](licenses/Plex.txt) · [Barlow](licenses/Barlow.txt) · [Noto Sans JP, signage subset](licenses/NotoSansJP.txt)




