# Scoot

Mobile-first Scratch editor built on scratch-vm.

Scoot is a block-based coding editor for phones and tablets. You stack blocks with your
thumbs and the sprite runs them on the stage above — the same idea as
[Scratch](https://scratch.mit.edu), rebuilt for a touchscreen instead of a mouse.

The editor is written from the ground up for touch: blocks are hand-drawn SVG with snap
previews that follow your finger, and the whole layout is a resizable stage over a script
editor. Under the hood it runs the real Scratch engine — `scratch-vm`, `scratch-render`
and `scratch-audio` — so blocks execute exactly as they do in Scratch.

<img height="500" alt="Screenshot 2026-12-14 at 21 44 46" src="https://github.com/user-attachments/assets/d4aaa1d2-5e09-4a26-99e0-e538f464c853" />


## Running it

```bash
npm install
npm start
```

Opens on [localhost:3000](http://localhost:3000). The UI is touch-only, so use a real
device or switch on device emulation in your browser's dev tools — a mouse won't drag
blocks.

| Command | What it does |
| --- | --- |
| `npm start` | Dev server |
| `npm run build` | Production build into `build/` |
| `npm test` | Unit tests (watch mode) |
| `npm run e2e` | Puppeteer e2e tests — needs `npm start` running |
| `npm run lint` | ESLint over `src/` |

## Credits

Built on [Scratch](https://scratch.mit.edu), © Massachusetts Institute of Technology,
BSD-3-Clause. Scratch is a trademark of MIT; this project is not affiliated with or
endorsed by the Scratch Team.
