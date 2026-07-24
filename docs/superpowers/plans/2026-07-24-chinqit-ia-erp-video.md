# ChinqIT IA+ERP Video Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produire une vidéo Remotion 25 s (1080×1920) « IA + ERP » pour ChinqIT avec motion graphics, TTS FR, musique légère, et export MP4.

**Architecture:** Composition `ChinqIT-IA-ERP` assemblant trois scènes (`Hook`, `Benefits`, `Cta`) via `<Sequence>`, fond réseau partagé, assets audio locaux dans `public/`. Le template `CaptionedVideo` reste intact.

**Tech Stack:** Remotion 4.0.498, React 19, TypeScript, Tailwind v4 (`@remotion/tailwind-v4`), `Html5Audio` + `staticFile`, TTS macOS `say` + `afconvert`, police `theboldfont.ttf` déjà dans `public/`.

## Global Constraints

- Format : 1080×1920, 30 fps, 750 frames (25 s)
- Composition ID exact : `ChinqIT-IA-ERP`
- Palette : noir fond, bleus logo, accents rouge logo
- CTA exact : ChinqIT + `www.chinqit.com` + `+222 38 08 93 36`
- Audio : TTS français + musique légère (voix prioritaire, musique volume bas)
- Assets runtime : uniquement fichiers locaux dans `public/` (pas d’API TTS au render)
- Ne pas modifier le comportement de `CaptionedVideo` / `sample-video.mp4`
- Textes UI et voix en français (copy de la spec)

## File Structure

| Fichier | Responsabilité |
|---------|----------------|
| `src/ChinqITVideo/constants.ts` | Couleurs, timings frames, copy texte |
| `src/ChinqITVideo/NetworkBackground.tsx` | Fond animé nœuds/réseau |
| `src/ChinqITVideo/Hook.tsx` | Scène 0:00–0:05 |
| `src/ChinqITVideo/Benefits.tsx` | Scène 0:05–0:15 (3 cartes) |
| `src/ChinqITVideo/Cta.tsx` | Scène 0:15–0:25 |
| `src/ChinqITVideo/index.tsx` | Root composition + Sequences + audio |
| `src/Root.tsx` | Enregistrement composition |
| `public/logo.png` | Logo entreprise |
| `public/voiceover.m4a` | Voix off TTS |
| `public/music.m4a` | Musique de fond |
| `scripts/generate-audio.sh` | Génère voiceover + musique |

---

### Task 1: Constants + assets logo

**Files:**
- Create: `src/ChinqITVideo/constants.ts`
- Create: `public/logo.png` (copie depuis `logo.png` racine)

**Interfaces:**
- Consumes: rien
- Produces: exports `COLORS`, `FPS`, `DURATION_IN_FRAMES`, `SCENE`, `COPY`, `BENEFITS`

- [ ] **Step 1: Copier le logo**

```bash
cp logo.png public/logo.png
ls -la public/logo.png
```

Expected: fichier présent, taille > 0

- [ ] **Step 2: Créer `src/ChinqITVideo/constants.ts`**

```ts
export const FPS = 30;
export const DURATION_IN_FRAMES = 750; // 25s

export const COLORS = {
  bg: "#000000",
  blue: "#2B6CFF",
  blueLight: "#5B9BFF",
  blueDark: "#0A2A6B",
  accent: "#E31C23",
  text: "#FFFFFF",
  textMuted: "#B8D0FF",
  cardBg: "rgba(10, 30, 80, 0.55)",
  cardBorder: "rgba(43, 108, 255, 0.85)",
} as const;

export const SCENE = {
  hook: { from: 0, duration: 150 },
  benefits: { from: 150, duration: 300 },
  cta: { from: 450, duration: 300 },
  benefitCard: 100, // ~3.33s each
} as const;

export const COPY = {
  hook: "L'IA dans votre ERP, ça sert à quoi concrètement ?",
  ctaBody:
    "Ne laissez pas vos concurrents prendre de l'avance. Intégrez l'IA dans votre infrastructure dès aujourd'hui avec ChinqIT.",
  brand: "ChinqIT",
  website: "www.chinqit.com",
  phone: "+222 38 08 93 36",
} as const;

export const BENEFITS = [
  {
    title: "Prédiction automatique des stocks",
    icon: "stocks" as const,
  },
  {
    title: "Analyse intelligente des ventes",
    icon: "sales" as const,
  },
  {
    title: "Automatisation des tâches répétitives",
    icon: "auto" as const,
  },
] as const;

export const VOICEOVER_SCRIPT = [
  COPY.hook,
  "Prédiction automatique des stocks.",
  "Analyse intelligente des ventes.",
  "Automatisation des tâches répétitives.",
  COPY.ctaBody,
].join(" ");
```

- [ ] **Step 3: Vérifier TypeScript sur le fichier**

```bash
npx tsc --noEmit 2>&1 | head -40
```

Expected: pas d’erreur liée à `constants.ts` (d’autres erreurs préexistantes possibles sur CaptionedVideo — les ignorer si non liées)

- [ ] **Step 4: Commit**

```bash
git add public/logo.png src/ChinqITVideo/constants.ts
git commit -m "feat: add ChinqIT video constants and logo asset"
```

---

### Task 2: NetworkBackground

**Files:**
- Create: `src/ChinqITVideo/NetworkBackground.tsx`

**Interfaces:**
- Consumes: `COLORS` from `./constants`
- Produces: `NetworkBackground` React component (no props)

- [ ] **Step 1: Implémenter le fond réseau animé**

```tsx
import React from "react";
import { AbsoluteFill, interpolate, useCurrentFrame } from "remotion";
import { COLORS } from "./constants";

type Node = { x: number; y: number };

const NODES: Node[] = [
  { x: 180, y: 320 },
  { x: 540, y: 220 },
  { x: 900, y: 340 },
  { x: 260, y: 780 },
  { x: 540, y: 920 },
  { x: 820, y: 760 },
  { x: 400, y: 1400 },
  { x: 720, y: 1520 },
];

const EDGES: Array<[number, number]> = [
  [0, 1],
  [1, 2],
  [0, 3],
  [1, 4],
  [2, 5],
  [3, 4],
  [4, 5],
  [3, 6],
  [5, 7],
  [6, 7],
];

export const NetworkBackground: React.FC = () => {
  const frame = useCurrentFrame();
  const pulse = interpolate(Math.sin(frame / 18), [-1, 1], [0.35, 0.85]);

  return (
    <AbsoluteFill style={{ backgroundColor: COLORS.bg }}>
      <AbsoluteFill
        style={{
          background: `radial-gradient(ellipse at 50% 30%, ${COLORS.blueDark}88 0%, transparent 55%)`,
          opacity: pulse,
        }}
      />
      <svg width={1080} height={1920} viewBox="0 0 1080 1920">
        {EDGES.map(([a, b], i) => {
          const n1 = NODES[a];
          const n2 = NODES[b];
          const opacity = interpolate(
            Math.sin(frame / 20 + i),
            [-1, 1],
            [0.25, 0.7],
          );
          return (
            <line
              key={`e-${i}`}
              x1={n1.x}
              y1={n1.y}
              x2={n2.x}
              y2={n2.y}
              stroke={COLORS.blue}
              strokeWidth={3}
              opacity={opacity}
            />
          );
        })}
        {NODES.map((n, i) => {
          const r = interpolate(
            Math.sin(frame / 15 + i * 0.7),
            [-1, 1],
            [8, 14],
          );
          return (
            <circle
              key={`n-${i}`}
              cx={n.x}
              cy={n.y}
              r={r}
              fill={COLORS.blueLight}
              opacity={0.9}
            />
          );
        })}
      </svg>
    </AbsoluteFill>
  );
};
```

- [ ] **Step 2: Smoke-check import**

Créer temporairement un fichier n’est pas nécessaire ; vérifier lint :

```bash
npx eslint src/ChinqITVideo/NetworkBackground.tsx
```

Expected: exit 0

- [ ] **Step 3: Commit**

```bash
git add src/ChinqITVideo/NetworkBackground.tsx
git commit -m "feat: add animated network background for ChinqIT video"
```

---

### Task 3: Scènes Hook, Benefits, Cta

**Files:**
- Create: `src/ChinqITVideo/Hook.tsx`
- Create: `src/ChinqITVideo/Benefits.tsx`
- Create: `src/ChinqITVideo/Cta.tsx`

**Interfaces:**
- Consumes: `COLORS`, `COPY`, `BENEFITS`, `SCENE` from `./constants` ; `NetworkBackground` ; `TheBoldFont` from `../load-font` ; `Img`, `staticFile` from `remotion`
- Produces: `Hook`, `Benefits`, `Cta` components (no required props ; chacun est conçu pour tourner dans sa Sequence)

- [ ] **Step 1: Créer `Hook.tsx`**

```tsx
import React, { useEffect, useState } from "react";
import {
  AbsoluteFill,
  Img,
  interpolate,
  spring,
  staticFile,
  useCurrentFrame,
  useDelayRender,
  useVideoConfig,
} from "remotion";
import { loadFont, TheBoldFont } from "../load-font";
import { COLORS, COPY } from "./constants";
import { NetworkBackground } from "./NetworkBackground";

export const Hook: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const { delayRender, continueRender } = useDelayRender();
  const [handle] = useState(() => delayRender());

  useEffect(() => {
    loadFont()
      .then(() => continueRender(handle))
      .catch((e) => {
        console.error(e);
        continueRender(handle);
      });
  }, [continueRender, handle]);

  const enter = spring({ frame, fps, config: { damping: 18 } });
  const opacity = interpolate(enter, [0, 1], [0, 1]);
  const scale = interpolate(enter, [0, 1], [0.92, 1]);

  return (
    <AbsoluteFill>
      <NetworkBackground />
      <AbsoluteFill
        style={{
          justifyContent: "center",
          alignItems: "center",
          padding: 64,
        }}
      >
        <div
          style={{
            opacity,
            transform: `scale(${scale})`,
            textAlign: "center",
            fontFamily: TheBoldFont,
            fontSize: 64,
            lineHeight: 1.2,
            color: COLORS.text,
            textShadow: `0 0 24px ${COLORS.blueDark}`,
          }}
        >
          {COPY.hook}
        </div>
      </AbsoluteFill>
      <Img
        src={staticFile("logo.png")}
        style={{
          position: "absolute",
          bottom: 80,
          left: "50%",
          transform: "translateX(-50%)",
          width: 180,
          opacity: interpolate(frame, [20, 50], [0, 0.9], {
            extrapolateLeft: "clamp",
            extrapolateRight: "clamp",
          }),
        }}
      />
    </AbsoluteFill>
  );
};
```

- [ ] **Step 2: Créer `Benefits.tsx`**

```tsx
import React, { useEffect, useState } from "react";
import {
  AbsoluteFill,
  interpolate,
  spring,
  useCurrentFrame,
  useDelayRender,
  useVideoConfig,
} from "remotion";
import { loadFont, TheBoldFont } from "../load-font";
import { BENEFITS, COLORS, SCENE } from "./constants";
import { NetworkBackground } from "./NetworkBackground";

const Icon: React.FC<{ type: (typeof BENEFITS)[number]["icon"] }> = ({
  type,
}) => {
  const common = {
    width: 120,
    height: 120,
    viewBox: "0 0 120 120",
  };
  if (type === "stocks") {
    return (
      <svg {...common}>
        <rect x="20" y="50" width="20" height="40" fill={COLORS.blue} />
        <rect x="50" y="30" width="20" height="60" fill={COLORS.blueLight} />
        <rect x="80" y="40" width="20" height="50" fill={COLORS.blue} />
        <circle cx="100" cy="28" r="8" fill={COLORS.accent} />
      </svg>
    );
  }
  if (type === "sales") {
    return (
      <svg {...common}>
        <polyline
          points="15,90 40,60 60,70 90,30 105,40"
          fill="none"
          stroke={COLORS.blueLight}
          strokeWidth="8"
          strokeLinecap="round"
          strokeLinejoin="round"
        />
        <circle cx="90" cy="30" r="8" fill={COLORS.accent} />
      </svg>
    );
  }
  return (
    <svg {...common}>
      <rect
        x="25"
        y="35"
        width="70"
        height="50"
        rx="8"
        fill="none"
        stroke={COLORS.blueLight}
        strokeWidth="6"
      />
      <path
        d="M45 60 h30 M60 45 v30"
        stroke={COLORS.accent}
        strokeWidth="6"
        strokeLinecap="round"
      />
    </svg>
  );
};

export const Benefits: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const { delayRender, continueRender } = useDelayRender();
  const [handle] = useState(() => delayRender());

  useEffect(() => {
    loadFont()
      .then(() => continueRender(handle))
      .catch((e) => {
        console.error(e);
        continueRender(handle);
      });
  }, [continueRender, handle]);

  const cardIndex = Math.min(
    BENEFITS.length - 1,
    Math.floor(frame / SCENE.benefitCard),
  );
  const localFrame = frame - cardIndex * SCENE.benefitCard;
  const enter = spring({
    frame: localFrame,
    fps,
    config: { damping: 16 },
  });
  const opacity = interpolate(enter, [0, 1], [0, 1]);
  const translateY = interpolate(enter, [0, 1], [40, 0]);
  const benefit = BENEFITS[cardIndex];

  return (
    <AbsoluteFill>
      <NetworkBackground />
      <AbsoluteFill
        style={{
          justifyContent: "center",
          alignItems: "center",
          padding: 56,
        }}
      >
        <div
          style={{
            opacity,
            transform: `translateY(${translateY}px)`,
            width: "100%",
            maxWidth: 900,
            background: COLORS.cardBg,
            border: `2px solid ${COLORS.cardBorder}`,
            borderTop: `4px solid ${COLORS.accent}`,
            borderRadius: 28,
            padding: "64px 48px",
            textAlign: "center",
            display: "flex",
            flexDirection: "column",
            alignItems: "center",
            gap: 36,
          }}
        >
          <Icon type={benefit.icon} />
          <div
            style={{
              fontFamily: TheBoldFont,
              fontSize: 52,
              lineHeight: 1.25,
              color: COLORS.text,
            }}
          >
            {benefit.title}
          </div>
        </div>
      </AbsoluteFill>
    </AbsoluteFill>
  );
};
```

- [ ] **Step 3: Créer `Cta.tsx`**

```tsx
import React, { useEffect, useState } from "react";
import {
  AbsoluteFill,
  Img,
  interpolate,
  spring,
  staticFile,
  useCurrentFrame,
  useDelayRender,
  useVideoConfig,
} from "remotion";
import { loadFont, TheBoldFont } from "../load-font";
import { COLORS, COPY } from "./constants";
import { NetworkBackground } from "./NetworkBackground";

export const Cta: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const { delayRender, continueRender } = useDelayRender();
  const [handle] = useState(() => delayRender());

  useEffect(() => {
    loadFont()
      .then(() => continueRender(handle))
      .catch((e) => {
        console.error(e);
        continueRender(handle);
      });
  }, [continueRender, handle]);

  const enter = spring({ frame, fps, config: { damping: 17 } });
  const opacity = interpolate(enter, [0, 1], [0, 1]);
  const scale = interpolate(enter, [0, 1], [0.94, 1]);

  return (
    <AbsoluteFill>
      <NetworkBackground />
      <AbsoluteFill
        style={{
          justifyContent: "center",
          alignItems: "center",
          padding: 56,
          gap: 28,
          flexDirection: "column",
          opacity,
          transform: `scale(${scale})`,
        }}
      >
        <div
          style={{
            fontFamily: TheBoldFont,
            fontSize: 44,
            lineHeight: 1.3,
            color: COLORS.text,
            textAlign: "center",
            marginBottom: 24,
          }}
        >
          {COPY.ctaBody}
        </div>
        <Img
          src={staticFile("logo.png")}
          style={{ width: 280, marginTop: 12, marginBottom: 12 }}
        />
        <div
          style={{
            fontFamily: TheBoldFont,
            fontSize: 40,
            color: COLORS.blueLight,
          }}
        >
          {COPY.website}
        </div>
        <div
          style={{
            fontFamily: TheBoldFont,
            fontSize: 36,
            color: COLORS.textMuted,
          }}
        >
          {COPY.phone}
        </div>
      </AbsoluteFill>
    </AbsoluteFill>
  );
};
```

- [ ] **Step 4: Lint des trois scènes**

```bash
npx eslint src/ChinqITVideo/Hook.tsx src/ChinqITVideo/Benefits.tsx src/ChinqITVideo/Cta.tsx
```

Expected: exit 0

- [ ] **Step 5: Commit**

```bash
git add src/ChinqITVideo/Hook.tsx src/ChinqITVideo/Benefits.tsx src/ChinqITVideo/Cta.tsx
git commit -m "feat: add Hook, Benefits, and CTA scenes"
```

---

### Task 4: Composition racine + Root registration

**Files:**
- Create: `src/ChinqITVideo/index.tsx`
- Modify: `src/Root.tsx`

**Interfaces:**
- Consumes: `Hook`, `Benefits`, `Cta`, `SCENE`, `DURATION_IN_FRAMES`, `FPS`
- Produces: `ChinqITVideo` component ; composition id `ChinqIT-IA-ERP` in Root

- [ ] **Step 1: Créer `src/ChinqITVideo/index.tsx` (visuel seul d’abord)**

```tsx
import React from "react";
import { AbsoluteFill, Sequence } from "remotion";
import { Benefits } from "./Benefits";
import { Cta } from "./Cta";
import { SCENE } from "./constants";
import { Hook } from "./Hook";

export const ChinqITVideo: React.FC = () => {
  return (
    <AbsoluteFill style={{ backgroundColor: "#000" }}>
      <Sequence
        from={SCENE.hook.from}
        durationInFrames={SCENE.hook.duration}
        name="Hook"
      >
        <Hook />
      </Sequence>
      <Sequence
        from={SCENE.benefits.from}
        durationInFrames={SCENE.benefits.duration}
        name="Benefits"
      >
        <Benefits />
      </Sequence>
      <Sequence
        from={SCENE.cta.from}
        durationInFrames={SCENE.cta.duration}
        name="CTA"
      >
        <Cta />
      </Sequence>
    </AbsoluteFill>
  );
};
```

- [ ] **Step 2: Modifier `src/Root.tsx` pour enregistrer la composition**

Remplacer le contenu de `src/Root.tsx` par :

```tsx
import "./index.css";
import { Composition, staticFile } from "remotion";
import {
  CaptionedVideo,
  calculateCaptionedVideoMetadata,
  captionedVideoSchema,
} from "./CaptionedVideo";
import { ChinqITVideo } from "./ChinqITVideo";
import { DURATION_IN_FRAMES, FPS } from "./ChinqITVideo/constants";

export const RemotionRoot: React.FC = () => {
  return (
    <>
      <Composition
        id="ChinqIT-IA-ERP"
        component={ChinqITVideo}
        durationInFrames={DURATION_IN_FRAMES}
        fps={FPS}
        width={1080}
        height={1920}
      />
      <Composition
        id="CaptionedVideo"
        component={CaptionedVideo}
        calculateMetadata={calculateCaptionedVideoMetadata}
        schema={captionedVideoSchema}
        width={1080}
        height={1920}
        defaultProps={{
          src: staticFile("sample-video.mp4"),
        }}
      />
    </>
  );
};
```

- [ ] **Step 3: Vérifier que la composition est listée**

```bash
npx remotion compositions
```

Expected: ligne contenant `ChinqIT-IA-ERP` avec `1080x1920`, `30` fps, durée ~25s / 750 frames

- [ ] **Step 4: Still de contrôle (frame hook)**

```bash
npx remotion still ChinqIT-IA-ERP out/still-hook.png --frame=40
ls -la out/still-hook.png
```

Expected: PNG créé

- [ ] **Step 5: Commit**

```bash
git add src/ChinqITVideo/index.tsx src/Root.tsx
git commit -m "feat: register ChinqIT-IA-ERP Remotion composition"
```

---

### Task 5: Génération audio TTS + musique

**Files:**
- Create: `scripts/generate-audio.sh`
- Create: `public/voiceover.m4a`
- Create: `public/music.m4a`

**Interfaces:**
- Consumes: `VOICEOVER_SCRIPT` (texte équivalent dans le script shell)
- Produces: `public/voiceover.m4a`, `public/music.m4a`

- [ ] **Step 1: Créer `scripts/generate-audio.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
PUBLIC="$ROOT/public"
TMP="$ROOT/tmp-audio"
mkdir -p "$TMP" "$PUBLIC"

VOICE="${VOICE:-Eddy (French (France))}"
SCRIPT="L'IA dans votre ERP, ça sert à quoi concrètement ? Prédiction automatique des stocks. Analyse intelligente des ventes. Automatisation des tâches répétitives. Ne laissez pas vos concurrents prendre de l'avance. Intégrez l'IA dans votre infrastructure dès aujourd'hui avec ChinqIT."

say -v "$VOICE" -r 190 -o "$TMP/voiceover.aiff" "$SCRIPT"
afconvert -f m4af -d aac "$TMP/voiceover.aiff" "$PUBLIC/voiceover.m4a"

python3 - "$TMP/music.wav" <<'PY'
import math, struct, sys, wave
path = sys.argv[1]
sr, dur = 44100, 25.0
n = int(sr * dur)
with wave.open(path, "w") as w:
    w.setnchannels(1)
    w.setsampwidth(2)
    w.setframerate(sr)
    for i in range(n):
        t = i / sr
        sample = 0.08 * math.sin(2 * math.pi * 110 * t)
        sample += 0.05 * math.sin(2 * math.pi * 165 * t)
        sample += 0.03 * math.sin(2 * math.pi * 220 * t)
        sample *= 0.65 + 0.35 * math.sin(2 * math.pi * 0.25 * t)
        w.writeframes(struct.pack("<h", int(max(-1, min(1, sample)) * 32767)))
PY

afconvert -f m4af -d aac "$TMP/music.wav" "$PUBLIC/music.m4a"
rm -rf "$TMP"
echo "Generated: $PUBLIC/voiceover.m4a $PUBLIC/music.m4a"
```

- [ ] **Step 2: Exécuter la génération**

```bash
chmod +x scripts/generate-audio.sh
./scripts/generate-audio.sh
ls -la public/voiceover.m4a public/music.m4a
```

Expected: les deux fichiers existent

- [ ] **Step 3: Mesurer la durée de la voix (ajuster si > 25s)**

```bash
afinfo public/voiceover.m4a | grep duration
```

Expected: durée ≤ ~24 s. Si trop longue : régénérer avec `say -r 190` (rate plus rapide) en modifiant le script : `say -v "$VOICE" -r 190 -o ...`

- [ ] **Step 4: Commit**

```bash
git add scripts/generate-audio.sh public/voiceover.m4a public/music.m4a
git commit -m "feat: add French TTS voiceover and soft music bed"
```

---

### Task 6: Brancher l’audio dans la composition + export

**Files:**
- Modify: `src/ChinqITVideo/index.tsx`
- Create: `out/chinqit-ia-erp.mp4` (artefact de render, ne pas committer si `out/` est gitignoré)

**Interfaces:**
- Consumes: `public/voiceover.m4a`, `public/music.m4a`
- Produces: composition avec `Html5Audio` ; MP4 exporté

- [ ] **Step 1: Ajouter l’audio dans `src/ChinqITVideo/index.tsx`**

```tsx
import React from "react";
import { AbsoluteFill, Html5Audio, Sequence, staticFile } from "remotion";
import { Benefits } from "./Benefits";
import { Cta } from "./Cta";
import { SCENE } from "./constants";
import { Hook } from "./Hook";

export const ChinqITVideo: React.FC = () => {
  return (
    <AbsoluteFill style={{ backgroundColor: "#000" }}>
      <Html5Audio src={staticFile("voiceover.m4a")} volume={1} />
      <Html5Audio src={staticFile("music.m4a")} volume={0.18} />
      <Sequence
        from={SCENE.hook.from}
        durationInFrames={SCENE.hook.duration}
        name="Hook"
      >
        <Hook />
      </Sequence>
      <Sequence
        from={SCENE.benefits.from}
        durationInFrames={SCENE.benefits.duration}
        name="Benefits"
      >
        <Benefits />
      </Sequence>
      <Sequence
        from={SCENE.cta.from}
        durationInFrames={SCENE.cta.duration}
        name="CTA"
      >
        <Cta />
      </Sequence>
    </AbsoluteFill>
  );
};
```

- [ ] **Step 2: Stills de contrôle multi-scènes**

```bash
npx remotion still ChinqIT-IA-ERP out/still-benefit.png --frame=250
npx remotion still ChinqIT-IA-ERP out/still-cta.png --frame=520
```

Expected: PNG créés ; carte bénéfice visible à 250 ; CTA + logo/contact à 520

- [ ] **Step 3: Render final**

```bash
npx remotion render ChinqIT-IA-ERP out/chinqit-ia-erp.mp4
ls -la out/chinqit-ia-erp.mp4
```

Expected: MP4 généré, durée ~25 s

- [ ] **Step 4: Lint + typecheck**

```bash
npm run lint
```

Expected: exit 0 (corriger toute erreur introduite dans `src/ChinqITVideo/**`)

- [ ] **Step 5: Commit code audio wiring**

```bash
git add src/ChinqITVideo/index.tsx
git commit -m "feat: wire voiceover and music into ChinqIT composition"
```

- [ ] **Step 6: Vérification critères de succès**

Checklist manuelle :
1. 25 s / 9:16 / lisible mobile  
2. 3 bénéfices concrets  
3. Palette + logo cohérents  
4. CTA : marque + URL + téléphone  
5. Voix FR + musique discrète  
6. `out/chinqit-ia-erp.mp4` rendu OK  

---

## Spec coverage (self-review)

| Exigence spec | Task |
|---------------|------|
| Format 1080×1920, 25s, 30fps | Task 1 constants + Task 4 Root |
| Mix C (réseau + cartes + CTA) | Tasks 2–3 |
| Palette logo | Task 1 `COLORS` |
| Textes hook / bénéfices / CTA | Tasks 1, 3 |
| Logo + www.chinqit.com + téléphone | Task 3 `Cta.tsx` |
| TTS FR + musique locale | Task 5–6 |
| Composition `ChinqIT-IA-ERP` | Task 4 |
| Export MP4 | Task 6 |
| Ne pas casser CaptionedVideo | Task 4 (composition conservée) |

## Placeholder scan

Aucun TBD / TODO / « implement later » dans les steps ci-dessus.
