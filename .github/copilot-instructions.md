# Copilot Instructions — Phaser + Next.js Game Project

## Project Overview

This is a **Phaser 4** game built with **Next.js 15** and **TypeScript 5**. It uses a React bridge pattern to allow two-way communication between the Next.js/React layer and the Phaser game engine.

- **Phaser**: `4.0.0`
- **Next.js**: `15.3.1`
- **React**: `19.0.0`
- **TypeScript**: `5`
- **Dev server**: `http://localhost:8080` (`npm run dev`)

---

## Project Structure

```
src/
  App.tsx                  # Middleware component — runs Phaser in client mode (no SSR)
  PhaserGame.tsx           # React ↔ Phaser bridge component (exposes game + scene via forwardRef)
  game/
    EventBus.ts            # Shared event bus for React ↔ Phaser communication
    main.ts                # Phaser game config and entry point (StartGame factory)
    scenes/
      Boot.ts              # Initial boot scene (loads minimal assets)
      Preloader.ts         # Asset preloading scene
      MainMenu.ts          # Main menu scene
      Game.ts              # Core gameplay scene
      GameOver.ts          # Game over scene
  pages/
    _document.tsx          # Custom HTML document (html/body tags)
    _app.tsx               # Next.js app component
    index.tsx              # Index page
  styles/
    globals.css            # Global CSS
    Home.module.css        # Home page module CSS
public/
  assets/                  # Static game assets (images, audio, video, etc.)
```

---

## Key Patterns & Conventions

### React ↔ Phaser Bridge

`PhaserGame.tsx` is the bridge between React and Phaser. It:
- Initialises the Phaser game instance inside `useLayoutEffect`
- Destroys the game on component unmount (cleanup)
- Exposes `game` and `scene` via `forwardRef` using the `IRefPhaserGame` interface
- Listens for the `current-scene-ready` EventBus event to track the active scene

**Accessing the game/scene from a React parent:**
```tsx
import { useRef } from 'react';
import { IRefPhaserGame, PhaserGame } from './PhaserGame';

const MyComponent = () => {
    const phaserRef = useRef<IRefPhaserGame>();

    const onSceneReady = (scene: Phaser.Scene) => {
        // scene is now accessible
    };

    return <PhaserGame ref={phaserRef} currentActiveScene={onSceneReady} />;
};
// Access: phaserRef.current.game, phaserRef.current.scene
```

### EventBus

`src/game/EventBus.ts` is a Phaser `EventEmitter` instance shared between React and Phaser. Use it for cross-boundary communication.

**Emitting from React:**
```ts
import { EventBus } from './game/EventBus';
EventBus.emit('event-name', data);
```

**Listening in Phaser:**
```ts
import { EventBus } from '../EventBus';
EventBus.on('event-name', (data) => { /* handle */ });
```

### Scene Registration

Every new Phaser Scene **must**:
1. Be added to the `scene` array in `src/game/main.ts`
2. Emit `'current-scene-ready'` via `EventBus` at the end of its `create()` method (required for React to track the active scene)

```ts
import { EventBus } from '../EventBus';

export class MyScene extends Phaser.Scene {
    constructor() {
        super('MyScene');
    }

    create() {
        // ... game objects and logic ...

        EventBus.emit('current-scene-ready', this);
    }
}
```

> You may omit the `EventBus.emit` call if React does not need a reference to this specific scene.

### Asset Loading

Place all static assets in `public/assets/`. Reference them in Phaser's `preload()` using a relative path:

```ts
preload() {
    this.load.image('background', 'assets/bg.png');
    this.load.audio('music', 'assets/music.ogg');
}
```

Assets are served directly by Next.js from the `public/` directory.

### Client-Only Rendering

Phaser manipulates the DOM and requires a browser environment. Always ensure `PhaserGame` is rendered only on the client side. Use `App.tsx` as a reference — it wraps the component to disable SSR.

---

## Coding Standards

- **Language**: TypeScript — use strict types, avoid `any`
- **Scenes**: One class per file, filename matches class name (e.g., `MyScene.ts`)
- **Imports**: Use named imports; import Phaser types from `phaser`
- **EventBus events**: Use kebab-case string names (e.g., `'player-died'`, `'score-updated'`)
- **Assets**: Kebab-case filenames in `public/assets/` (e.g., `player-sprite.png`)
- **No SSR for game components**: Never import or render Phaser code in server-side Next.js contexts

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server on `http://localhost:8080` |
| `npm run build` | Production build |
| `npm run dev-nolog` | Dev server without anonymous telemetry |
| `npm run build-nolog` | Production build without anonymous telemetry |

---

## Useful References

- [Phaser 4 API Docs](https://docs.phaser.io/)
- [Phaser Examples](https://labs.phaser.io/)
- [Next.js Docs](https://nextjs.org/docs)
- [template-nextjs on GitHub](https://github.com/phaserjs/template-nextjs)
