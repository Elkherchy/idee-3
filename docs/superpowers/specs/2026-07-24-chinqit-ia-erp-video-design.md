# ChinqIT — Vidéo promo IA + ERP (design)

**Date :** 2026-07-24  
**Statut :** Validé en brainstorming — en attente relecture utilisateur avant plan d’implémentation  
**Livrable :** Composition Remotion + export MP4 réseaux sociaux

## Objectif

Positionner ChinqIT comme pionnier de l’intégration de l’IA dans les processus B2B locaux, en expliquant simplement ce que l’IA apporte concrètement dans la gestion quotidienne d’une entreprise.

**Titre / accroche :** « IA + ERP : La combinaison gagnante »

## Décisions validées

| Sujet | Choix |
|-------|--------|
| Livrable | Composition Remotion complète + export prêt réseaux |
| Format | Vertical 9:16 — 1080×1920 |
| Durée | 25 secondes @ 30 fps (750 frames) |
| Style | Mix C — intro réseau tech + cartes bénéfices illustrées + CTA |
| Palette | Couleurs logo entreprise (fond noir, bleus réseau, accents rouge) |
| Audio | Voix off TTS français + musique de fond légère |
| CTA | ChinqIT + www.chinqit.com + +222 38 08 93 36 |
| Logo source | `logo.png` (copié vers `public/logo.png` à l’implémentation) |

## Structure & timing

| Temps | Frames (30 fps) | Scène | Contenu |
|-------|-----------------|-------|---------|
| 0:00–0:05 | 0–150 | Hook | Effets réseau / lumières bleues. Texte : « L'IA dans votre ERP, ça sert à quoi concrètement ? » |
| 0:05–0:15 | 150–450 | Bénéfices | Trois cartes (~3,3 s / ~100 frames chacune) |
| 0:15–0:25 | 450–750 | CTA | Message concurrentiel + logo + site + téléphone |

### Cartes bénéfices (0:05–0:15)

1. Prédiction automatique des stocks  
2. Analyse intelligente des ventes  
3. Automatisation des tâches répétitives  

## Direction visuelle

### Palette (dérivée du logo)

- Fond : noir (`#000000` / near-black)
- Primaire : bleu royal / cyan-bleu du réseau logo
- Secondaire : bleu marine des nœuds externes
- Accent : rouge vif (points du « i » / « t » du logo)
- Texte : blanc / bleu clair pour lisibilité

### Scène Hook (0:00–0:05)

- Fond noir avec animation de nœuds / hexagone / liaisons (écho structure logo)
- Lumières / glow bleus subtils (pas de glow excessif qui casse la lisibilité)
- Texte central en gras, apparition progressive (fade + léger scale)
- Logo ChinqIT discret (coin ou bas)

### Scène Bénéfices (0:05–0:15)

- Une carte à la fois (slide ou fade)
- Chaque carte : icône simple + titre bénéfice
- Conteneur semi-transparent, bordure bleue, accent rouge léger
- Pas de mockups ERP denses (éviter surcharge en 9:16)

### Scène CTA (0:15–0:25)

- Texte : « Ne laissez pas vos concurrents prendre de l'avance. Intégrez l'IA dans votre infrastructure dès aujourd'hui avec ChinqIT. »
- Logo ChinqIT en grand
- `www.chinqit.com`
- `+222 38 08 93 36`

## Audio

### Script voix off (français)

1. **Hook :** « L'IA dans votre ERP, ça sert à quoi concrètement ? »  
2. **Bénéfices :** enchaînement clair des trois bénéfices (stocks → ventes → automatisation)  
3. **CTA :** « Ne laissez pas vos concurrents prendre de l'avance. Intégrez l'IA dans votre infrastructure dès aujourd'hui avec ChinqIT. »

### Musique

- Boucle tech légère
- Volume bas sous la voix (voix prioritaire)
- Fichier placé dans `public/`

### TTS

- Génération TTS français synchronisée au timing des scènes
- Fichier audio dans `public/`
- Pas de dépendance runtime externe au render Remotion (assets locaux)

## Architecture technique Remotion

### Composition

- **ID :** `ChinqIT-IA-ERP`
- **Dimensions :** 1080×1920
- **Durée :** 750 frames @ 30 fps
- Enregistrement dans `src/Root.tsx`

### Structure de fichiers (cible)

```
src/
  ChinqITVideo/
    index.tsx          # Composition racine + Sequences
    Hook.tsx           # 0:00–0:05
    Benefits.tsx       # 0:05–0:15
    Cta.tsx            # 0:15–0:25
    NetworkBackground.tsx
    constants.ts       # couleurs, timings, textes
public/
  logo.png
  voiceover.mp3        # (ou .wav)
  music.mp3            # (ou .wav)
```

### Comportement

- Scènes via `<Sequence>` Remotion
- Animations via `useCurrentFrame` / `interpolate` / `@remotion/animation-utils` selon patterns du projet
- Audio via `<Audio>` Remotion (voix + musique)
- Le template `CaptionedVideo` existant reste inchangé (hors scope)

## Export

```bash
npx remotion render ChinqIT-IA-ERP out/chinqit-ia-erp.mp4
```

Preview : `npm run dev` → composition `ChinqIT-IA-ERP` dans Remotion Studio.

## Hors scope

- Captions TikTok / Whisper sur `sample-video.mp4`
- Variantes 1:1 et 16:9
- Site web, landing page, ou backend
- Voix enregistrée humaine (TTS uniquement pour cette version)

## Critères de succès

1. Vidéo 25 s, 9:16, lisible sur mobile  
2. Message pédagogique clair (3 bénéfices concrets)  
3. Branding logo cohérent (couleurs + logo)  
4. CTA complet (marque + URL + téléphone)  
5. Audio FR synchronisé + musique non intrusive  
6. Export MP4 rendu avec succès via Remotion  
