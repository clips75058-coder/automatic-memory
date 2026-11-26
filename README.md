# ClipForge — AI short-video website starter

A responsive React + Vite website inspired by the uploaded OpenShorts project and its Night Foundry design notes. It includes a creator dashboard, YouTube URL/file input, clip-count and aspect-ratio controls, sample generated-clips library, and mobile navigation.

## Run locally

1. Install Node.js 18 or newer.
2. Extract this folder.
3. In this folder run:

   ```bash
   npm install
   npm run dev
   ```
4. Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build for hosting

```bash
npm run build
```

Upload the generated `dist/` folder to Netlify, Vercel, Cloudflare Pages, or any static host. For Vercel, the framework preset is Vite, build command `npm run build`, output directory `dist`.

## Important: AI processing status

This package is a working front-end starter/demo. The Generate action currently demonstrates the flow and shows sample clip cards; it does **not** download YouTube videos, call Claude/Gemini, render MP4 files, or create real clips. To enable real processing, connect a secure backend API and video worker (FFmpeg), configure the AI provider server-side, and replace the demo `start()` handler in `src/App.jsx` with calls to that API. Never put private API keys in frontend code.

The uploaded ZIPs contain a larger OpenShorts codebase, but the archive contents are flattened and omit expected paths such as `src/main.jsx`, `public/`, and other deployment assets. This standalone starter avoids claiming that incomplete source bundle is already deployable.
