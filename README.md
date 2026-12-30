# Video Editor (UI Prototype)

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/video-editor)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A browser-based media editor interface built with Next.js and Mantine. You upload an image or a video, preview it on a canvas, set its size and a start and end time, and play it back along a timeline. Everything runs on the client, so files never leave your machine.

## Features

- **Upload images or videos.** Other file types are rejected.
- **Live preview** in a canvas that keeps a 16:9 aspect ratio and resizes with the window.
- **Resize media** with width and height inputs.
- **Trim timing** with start and end time inputs. Images default to 5 seconds.
- **Playback controls**: play, pause, skip back and skip forward.
- **A timeline slider** with an `mm:ss.0` time readout.
- A sidebar layout with Tabler icons.

> This is a front-end prototype. Edits are shown in the preview, but there's no export or rendering step yet.

## Tech stack

- Next.js 15 (App Router)
- React 19
- TypeScript
- Mantine 7 and Tabler Icons
- Tailwind CSS 4

## Getting started

```bash
git clone https://github.com/tirthchoksi72/video-editor.git
cd video-editor
npm install
npm run dev
```

Open http://localhost:3000.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Ideas for next steps

- Export trimmed or resized media with `ffmpeg.wasm`
- Support several clips on a multi-track timeline
- Add text overlays and transitions
