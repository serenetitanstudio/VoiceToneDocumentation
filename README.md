# Voice Tone Runtime — Unreal Engine 5.7 Plugin

Real-time, language-agnostic voice tone classification for gameplay. Add one component, wire one Blueprint event, and your game reacts to how players sound.

## What It Does

Analyzes live microphone input and classifies the speaker's vocal tone into stable, gameplay-ready outputs:

**Polarity** (primary API): Pleasant, Negative, Neutral, Silence

**Category** (detailed): Happy, Soft, Harsh, Sad, Neutral, Silence

**Continuous axes**: Arousal (0–1), Valence (0–1), Pleasant vs Negative Delta (-1 to +1)

Uses acoustic features only — no speech-to-text, no ML model, no cloud API, no external dependencies. Works in any language because it listens to *how* you sound, not *what* you say.

## Key Features

**Speaker-adaptive calibration.** Learns each player's individual voice characteristics in ~5 seconds of natural speech. No "speak now" prompt needed — calibration happens silently in the background.

**Temporal stability.** Majority voting with hysteresis prevents frame-to-frame flickering. Output changes only when the speaker's tone genuinely shifts.

**Zero setup for designers.** Drop the component onto any Actor, bind OnVoiceToneChanged, and you have working voice tone detection. Every property has sensible defaults.

**Lightweight.** Pure C++ with no third-party libraries. Runs on the game thread at ~12 Hz with negligible CPU overhead.

## Prerequisites

Before using the plugin, verify:

1. **AudioCapture plugin is enabled.** Go to Edit → Plugins, search "Audio Capture", and enable it. Restart the editor if you just enabled it.
2. **Windows microphone permissions.** In Windows Settings → Privacy → Microphone, ensure "Allow apps to access your microphone" is On and Unreal Engine is not blocked.
3. **Correct default recording device.** Right-click the speaker icon in your Windows taskbar → Sounds → Recording tab. Confirm your intended microphone is set as the Default Device.

Without these three steps, the plugin will receive no audio data and will not function.

## Install

1. Close Unreal Editor.
2. Copy this folder into your project at `<YourProject>/Plugins/VoiceToneRuntime/`
3. Re-open the project. Allow Unreal to rebuild modules if prompted.
4. Verify AudioCapture is enabled (see Prerequisites above).
5. Hit Play and grant microphone permission when prompted.

## Quick Start (2 Minutes)

1. Create a new Blueprint Actor (or open any existing one).
2. In the Components panel, click **+ Add** and search **Voice Tone Analyzer**.
3. Select the component. In the Details panel, scroll to the Events section and click the **+** next to **On Voice Tone Changed**.
4. From the Tone Frame pin, add **Break FVoiceToneFrame**, then wire **Polarity** to a **Print String** node.
5. Enable **Debug Logging** on the component for initial testing (Details panel → Voice Tone → Debug section).
6. Place the actor in a level, hit Play, and speak.

See `Docs/BlueprintQuickStart.md` for a detailed walkthrough with troubleshooting.

## Gameplay Integration

**Single-value approach** — for most games, one node is all you need:

`Get Pleasant Vs Negative Delta` returns a float from **-1.0** (harsh/angry) to **+1.0** (gentle/pleasant). Wire it into any gameplay variable: NPC trust, animal comfort, tension meters, dialogue branching, stealth detection modifiers.

**Category approach** — use `Category` or `Polarity` for discrete state changes:

| Player's voice | Category | Polarity | Gameplay example |
|---|---|---|---|
| Calm, gentle, soothing | Soft | Pleasant | Animals approach, NPCs relax |
| Excited, upbeat, melodic | Happy | Pleasant | Crowd cheers, morale boost |
| Normal conversational | Neutral | Neutral | No effect |
| Angry, shouting, rough | Harsh | Negative | Animals flee, NPCs become defensive |
| Low, flat, monotone | Sad | Negative | NPCs show concern |
| Not speaking | Silence | Silence | Timer-based fallback |

**Continuous approach** — use `Arousal` and `Valence` to drive blend trees, particle effects, color shifts, or any system that benefits from smooth continuous input.

## Tunable Properties

| Property | Default | What it does |
|---|---|---|
| Auto Start | true | Begin analyzing on BeginPlay |
| Analysis Interval | 0.08s | Time between analysis passes (~12 Hz) |
| Analysis Window | 0.50s | Audio window length per analysis pass |
| Feature Smoothing | 0.65 | EMA smoothing on acoustic features |
| Voting Window | 1.5s | History length for majority voting |
| Hysteresis Margin | 0.08 | Winner must lead by this margin to switch |
| Incumbent Bonus | 0.15 | Current category gets bonus votes for stability |
| Silence Holdover | 1.0s | Bridges brief pauses between words |
| Warmup Frames | 60 | Voiced frames before calibration completes (~5s) |
| Min Vocal Presence | 0.10 | VP threshold for a frame to enter voting |
| Debug Logging | false | Enable verbose output log (disable for shipping) |

## Blueprint Nodes

**Events:**
- `On Voice Tone Changed` — fires only when category switches (recommended for most uses)
- `On Voice Tone Updated` — fires every analysis interval
- `On Calibration Completed` — fires when speaker baseline is established

**Queries:**
- `Get Latest Tone Frame` — full frame struct with all outputs
- `Get Calibration Profile` — current speaker baselines
- `Is Analyzing` / `Is Calibrated` — status checks

**Helper Library (pure nodes, no execution wire needed):**
- `Get Core Outputs` — all key values in one node
- `Get Pleasant Vs Negative Delta` — single gameplay float (-1 to +1)
- `Get Pleasantness` / `Get Negativity` — confidence-weighted scores
- `Get Arousal` / `Get Valence` — circumplex dimension values
- `Get Dominant Tone Score` / `Get Polarity Strength` — score magnitudes
- `Is Pleasant Tone` / `Is Negative Tone` — boolean category checks
- `Is Pleasant Polarity` / `Is Negative Polarity` — boolean polarity checks
- `Is Active Voice Frame` — is someone speaking?
- `Get Tone Label` / `Get Tone Polarity Label` — human-readable text for debug UI

## Troubleshooting

**No output at all / "No audio data" warning:**
The plugin is not receiving microphone audio. Verify AudioCapture plugin is enabled, microphone is the default recording device in Windows, and Windows has granted mic permissions to Unreal Engine.

**Output stays Silence while speaking:**
Check the RMS value in the Output Log (enable Debug Logging). If RMS is below 0.002 during speech, your mic gain is too low. Increase it in Windows Sound settings → Recording → Properties → Levels.

**Everything reads Neutral:**
Normal during the first ~5 seconds (calibration warmup). After the "Adaptive calibration warmed up" log message, try exaggerated harsh/pleasant tones to verify.

## How It Works

The plugin extracts 8 acoustic features from each audio window, normalizes them against the speaker's adaptive baseline, maps them to arousal/valence coordinates, then scores each category using multiplicative gating. A temporal majority vote with incumbent bonus produces the final stable output.

## Requirements

- Unreal Engine 5.7
- Windows (Win64)
- A microphone (any USB, headset, or built-in mic)
- AudioCapture plugin enabled (ships with UE5)

## Limitations

- This is a prosody/acoustics analyzer, not a semantic model. It does not understand word meanings, sarcasm, or irony.
- Classification accuracy improves with clear audio. Heavy background noise or multiple simultaneous speakers will reduce accuracy.
- The first ~5 seconds of speech are the calibration warmup period. Classification is less accurate during this window.
- Polarity (Pleasant/Negative/Neutral) is the primary reliable output. Fine-grained 5-category classification is a weaker guarantee.

## Support

For questions, bugs, or feature requests, contact Serene Titan through the Fab store page.
