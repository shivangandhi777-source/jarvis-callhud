# J.A.R.V.I.S. — home HUD and call screen

Two self-contained pages, no build step, no dependencies.

- `index.html` — the home HUD. One central circular unit (five tracks, a glowing core, two bright broken arcs, fine ticks), two round meters at the left (mic level, battery), a telemetry column at the right reading real device values, a thin status strip, a LISTENING pill with a waveform driven by the real microphone, and six circular modules along the bottom.
- `call.html` — the call screen, in the same language.

Live: https://shivangandhi777-source.github.io/jarvis-callhud/

## Looks

The HUD look is the default. The mountain looks are the same twelve the app already has, selectable from the Looks module; each one sets its own accent and its own scene. The choice is remembered on the device.

## What is real on this screen

The clock, the date, the zone, the network state, the battery, the core count, the memory class, the viewport, the speech-engine check and the session timer all come from the browser. The mic meter and the waveform move only when the microphone is actually open. Nothing is a placeholder number.

## What it is not

- It draws inside this page, not over a live WhatsApp call or the phone dialler. A web page cannot draw over another app's call screen.
- Android does not let a web page record the other person on a call, so the call screen's live text is your side only.
- No caller, transcript or summary is faked. If the microphone is blocked or the browser has no speech engine, the page says so.

## Privacy

Nothing is stored or uploaded. The mic opens when you tap to listen and closes when you tap again; the transcript lives in memory only. Live text uses the browser's own speech recognition, which may process your voice online. The only outside request is the Rajdhani font.
