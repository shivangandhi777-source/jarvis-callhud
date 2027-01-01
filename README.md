# JARVIS — Call HUD

A call screen for JARVIS. Full-screen dark, an arc-reactor ring in the centre that pulses with your real voice from the microphone, your own words as live text under the ring, a stop button, and a card at the end with the duration and the transcript.

Live: https://shivangandhi777-source.github.io/jarvis-callhud/

## What it is not

- It draws inside this page, not over a live WhatsApp call or the phone dialler. A web page cannot draw over another app's call screen.
- Android does not let a web page record the other person on a call, so the live text is your side only.
- No caller, transcript or summary is faked. If the microphone is blocked or the browser has no speech engine, the page says so.

## Privacy

The page stores nothing and uploads nothing. The call transcript stays in the page's memory and disappears when it closes. Live text uses the browser's own speech recognition, which may process your voice online (Chrome sends it to Google's speech service).

## Run it

Open `index.html`. Chrome asks for the microphone once. Everything else is self-contained; the only outside request is the Rajdhani font.

## Files

- `index.html` — the whole screen, no build step, no dependencies.
