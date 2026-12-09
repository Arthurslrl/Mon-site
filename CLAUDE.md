@AGENTS.md

# Projet

Site Next.js 16 (App Router, React 19, Tailwind 4, framer-motion) avec deux pages indépendantes :
- `/` — Pizzeria Loulou (Valras-Plage). Composants dans `app/components/`. Polices Cormorant (titres) + Jost (texte). Palette italienne dans `app/globals.css` (crème, rouge tomate, terracotta, or, vert basilic) : réutiliser les variables, ne pas inventer de couleurs.
- `/flow` — landing SaaS Flow. Composants dans `app/flow/components/`, police Plus Jakarta Sans.

Commandes : `npm run dev`, `npm run lint`, `npm run build`.

# Règles

- Commits en français, préfixe `feat:` / `fix:` / `refactor:`.
- Design : une seule direction visuelle, celle déjà en place. Skills disponibles : `ui-ux-pro-max` (référence), `design-taste-frontend` (direction), `web-design-guidelines` (audit final). Si un style de marque est demandé (« comme Stripe »), lire `.claude/design-md/<marque>/DESIGN.md`.
- Avant de commiter un changement visuel : lancer l'agent `site-reviewer` (lint, build, captures desktop + mobile) et corriger ce qu'il signale.
