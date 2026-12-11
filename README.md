# OutfitBuddy

**A live video + voice fashion assistant.** Point your camera at your outfit, talk to it, and it answers out loud (with a running transcript) like a stylist on a video call. Built on Gemini 2.0 Flash's real-time multimodal API.

<p align="center">
  <img src="docs/screenshot.jpg" alt="OutfitBuddy running: camera preview with a speaking indicator on the left, Style Chat transcript on the right" width="820">
</p>

> **Walkthrough clip:** [`docs/walkthrough.mp4`](docs/walkthrough.mp4) (~56 s). An animated explainer (1080p) built from this repo's code, real UI screenshots and documented results. It is not a live recording of a session.

## What it does

- Streams **camera frames and microphone audio** to Gemini over a single WebSocket.
- Plays the model's **voice reply** (PCM audio) and shows a **transcript** in the Style Chat panel.
- A system prompt (`system-prompt.md`, `app/config/prompts.ts`) makes the model act as a friendly stylist: it asks about the occasion and time of day, then comments on colour, fit and accessories.
- Speaking indicator and audio-level bar so you can tell when the assistant is talking.

## Architecture

<p align="center"><img src="docs/architecture.jpg" alt="Architecture diagram: browser captures video and audio, CameraPreview and AudioWorklet feed GeminiWebSocket service, replies go to an audio output manager and chat UI, with a Gemini transcription step" width="820"></p>

| Piece | File | Role |
|---|---|---|
| Camera / mic capture | `app/components/CameraPreview.tsx` | `getUserMedia`, sends frames as base64 JPEG |
| Audio capture | `public/worklets/audio-processor.js` | `AudioWorklet` that emits PCM chunks |
| Realtime session | `app/services/geminiWebSocket.ts` | WebSocket to `models/gemini-2.0-flash-exp`, voice `Charon`, queues audio playback |
| Transcription | `app/services/transcriptionService.ts` | WAV → Gemini (`gemini-1.5-pro` in code; the diagram labels it Flash-Lite) → text for the chat panel |
| Audio helpers | `app/utils/audioUtils.ts` | PCM / WAV conversion |
| UI | `app/components/*`, `components/ui/*` | Next.js App Router, Tailwind, shadcn/ui (Radix) |

## Tech stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS · shadcn/ui + Radix · Gemini 2.0 Flash (Multimodal Live API) · Web Audio API / AudioWorklet · WebSocket

## Run it locally

You need Node.js 18+, a webcam, a microphone and a **Google AI Studio API key**.

```bash
git clone https://github.com/avir2105/OutfitBuddy.git
cd OutfitBuddy
npm install
echo "NEXT_PUBLIC_GEMINI_API_KEY=your_key_here" > .env.local
npm run dev
```

Open <http://localhost:3000>, allow camera and microphone access, and start talking.

> **Security note.** The key is read from a `NEXT_PUBLIC_` variable, so it is shipped to the browser. That is fine for a local demo with your own key; do **not** deploy it publicly with a key you care about. For a public deployment, mint short-lived tokens from a small server route instead.

## Known limitations

- Uses the experimental `gemini-2.0-flash-exp` model name; Google may retire or rename it, in which case update `MODEL` in `app/services/geminiWebSocket.ts`.
- No conversation history is stored between sessions.
- No automated tests yet. `CameraPreview.old.tsx` / `CameraPreview.new.tsx` are earlier iterations kept for reference.
- Mobile layout stacks video above chat but has not been tuned on real devices.

## Ideas for next steps

Style history and outfit cataloguing, seasonal trend awareness, shopping suggestions for wardrobe gaps, multi-language support. More background in [`Project.md`](Project.md).

## Author

Avinash Rajput · [GitHub](https://github.com/avir2105) · [LinkedIn](https://www.linkedin.com/in/avinashsinghrajput21052003)
