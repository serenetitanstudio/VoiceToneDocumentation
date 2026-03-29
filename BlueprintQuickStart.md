# Blueprint Quick Start — Voice Tone Runtime

## Before You Start

1. In **Edit → Plugins**, search **Audio Capture** and make sure it is **enabled**. Restart the editor if you just enabled it.
2. In **Windows Settings → Privacy → Microphone**, make sure "Allow apps to access your microphone" is **On** and Unreal Engine is not blocked.
3. Right-click the speaker icon in your Windows taskbar → **Sounds → Recording** tab. Confirm your intended microphone is set as the **Default Device**. If you are using a headset, it should appear here, not "Stereo Mix" or a monitor audio device.

These three steps are required. Without them, the plugin will receive no audio data and classification will not work.

## 1. Create a Test Actor

In the Content Browser, click **+ Add → Blueprint Class → Actor**. Name it `BP_VoiceToneTest`. Double-click to open it.

## 2. Add the Component

In the **Components panel** (top left of the Blueprint editor), click **+ Add**, search **Voice Tone Analyzer**, and add it.

Select the newly added **VoiceToneAnalyzer** component. In the **Details panel** on the right, confirm:
- **Auto Start** is checked (enabled by default)
- **Enable Debug Logging** is checked — turn this on for initial testing so you can see frame-by-frame output in the Output Log

## 3. Wire Up the Event Graph (Reliable Method)

There are two ways to bind the event. Use **Method A** (recommended) as it works consistently across all Blueprint types.

### Method A — Details Panel Event Binding (Recommended)

1. Click the **VoiceToneAnalyzer** component in the Components panel to select it.
2. In the **Details panel**, scroll down to the **Events** section (near the bottom, with green + buttons).
3. Click the **+** button next to **On Voice Tone Changed**.
4. This creates an event node in your Event Graph automatically.
5. From the **Tone Frame** pin on the event node, drag off and select **Break FVoiceToneFrame**.
6. From the **Polarity** pin on the break node, drag off and add a **Print String** node. Connect the **Polarity** enum output to the **In String** input (a conversion node will be created automatically).

### Method B — Event Graph Wiring (Alternative)

1. Open the **Event Graph** tab.
2. Right-click in empty space and search for **Add Event → Voice Tone → On Voice Tone Changed**.
3. If that does not appear, drag the **VoiceToneAnalyzer** component from the Components panel into the graph. Right-click the component node, then look under **Events** for **On Voice Tone Changed**.
4. Wire the output as described in Method A steps 5-6.

Your completed graph should look like this:

```
[On Voice Tone Changed (VoiceToneAnalyzer)]
         |
  [Break FVoiceToneFrame]
         |
  [Polarity] ──→ [Print String]
```

## 4. Place the Actor in the Level

Click **Compile** (top left toolbar), then **Save**. Drag `BP_VoiceToneTest` from the Content Browser into your level viewport.

## 5. Play and Test

1. Click **Play** (Alt+P).
2. Open the **Output Log** if not already visible: **Window → Developer Tools → Output Log**.
3. Start speaking in a normal voice. You should see:
   - `LogVoiceTone: Voice tone analysis started (XXXXX Hz, X ch)` confirming the mic is connected
   - `LogVoiceTone: DEBUG:` lines showing frame-by-frame analysis (if Debug Logging is enabled)
   - `LogVoiceTone: Adaptive calibration warmed up` after ~5 seconds of speech
   - Polarity values printed to the viewport when the tone category changes

4. After calibration completes, try different vocal tones:

| Your voice | Expected output |
|---|---|
| Calm, gentle, soft-spoken | Soft / Pleasant |
| Excited, enthusiastic, upbeat | Happy / Pleasant |
| Angry, harsh, aggressive | Harsh / Negative |
| Normal conversational | Neutral |
| Stop talking for 1+ seconds | Silence |

Exaggerate at first to verify each category, then try natural speech.

## 6. Troubleshooting

**No output at all / "No audio data from capture device" warning:**
- The plugin is not receiving microphone audio. Check:
  - Is AudioCapture plugin enabled? (Edit → Plugins → search "Audio Capture")
  - Is your microphone set as the Default Recording Device in Windows Sound settings?
  - Has Windows granted microphone permission to Unreal Engine?
  - Try restarting the editor after enabling AudioCapture.

**DEBUG lines appear but no VOTED/category changes:**
- The plugin is analyzing but not detecting enough vocal presence to vote. Check:
  - Are you speaking loudly enough? The mic may be very far away or muted.
  - Is the microphone gain turned up in Windows Sound settings → Recording → Properties → Levels?
  - Wait at least 5 seconds of continuous speech for calibration to complete.

**Everything says "Silence" even while speaking:**
- Your RMS levels may be below the silence threshold. In the DEBUG output, check the `RMS=` value. If it is below 0.002 while you are speaking, your mic gain is too low. Increase it in Windows Sound settings.

**Output stays "Neutral" for everything:**
- This is normal during the first ~5 seconds (calibration warmup). After you see the "Adaptive calibration warmed up" log message, try exaggerated harsh/pleasant tones to verify detection is working.

**Blueprint event node does not fire:**
- Make sure you are using **On Voice Tone Changed** (fires on category transitions) rather than **On Voice Tone Updated** (fires every frame). If no transitions occur, no events fire. Switch to On Voice Tone Updated for continuous output during testing.
- Verify the actor containing the component is placed in the level and the level is the one being played.

## 7. Gameplay Integration

For most games, one node is all you need:

```
[On Voice Tone Updated] → [Get Pleasant Vs Negative Delta]
```

This returns a float from **-1.0** (harsh/angry) to **+1.0** (gentle/pleasant). Wire it into any gameplay variable: NPC trust, animal comfort, tension meters, dialogue branching, stealth detection.

## 8. Arousal and Valence

Two continuous outputs for driving blend trees, particle effects, or color shifts:

- **Arousal** (0 = calm, 1 = energetic): vocal energy level
- **Valence** (0 = negative, 1 = positive): vocal pleasantness

Access via **Get Core Outputs** or the individual **Get Arousal** / **Get Valence** helper nodes.

## 9. Key Properties to Tune

| Property | What it does | Increase to... | Decrease to... |
|---|---|---|---|
| Voting Window Seconds | History window for majority voting | More stable, slower reaction | Faster reaction, less stable |
| Hysteresis Margin | Required lead to switch category | Prevent flip-flopping | Allow faster transitions |
| Incumbent Bonus | Bonus votes for current category | Lock in harder | Allow easier switches |
| Feature Smoothing | EMA on acoustic features | Smoother, less jitter | More responsive |
| Warmup Frames | Frames before calibration completes | More accurate baseline | Faster startup |
| Silence Holdover | How long to bridge brief pauses | Fewer silence blips mid-speech | Faster silence detection |
| Debug Logging | Verbose output log | See per-frame scores | Clean log for shipping |

## 10. Disabling Debug Logging for Shipping

Before packaging your game, uncheck **Enable Debug Logging** on the component. This prevents any per-frame log output in shipping builds.
