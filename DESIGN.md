---
version: alpha
name: Pragma4
colors:
  primary: "#14161C"
  bg: "#F3F2EF"
  surface: "#FAF9F6"
  white: "#FFFFFF"
  text: "#14161C"
  text-secondary: "#2A2C33"
  muted: "#6B6A66"
  border: "#E0DDD6"
  accent: "#2BC77A"
  accent-contrast: "#14161C"
  accent-ink: "#117A49"
  accent-soft: "#E2F5EA"
  dark: "#0B0B0C"
  dark-border: "#26262A"
  error-ink: "#A23A2C"
  error-soft: "#FBEDEA"
  warning-ink: "#8F5600"
  warning-soft: "#FDF3E1"
typography:
  display:
    fontFamily: Poppins
    fontSize: 76px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.03em
  h2:
    fontFamily: Poppins
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  h3:
    fontFamily: Poppins
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
  lead:
    fontFamily: Poppins
    fontSize: 21px
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  button:
    fontFamily: Poppins
    fontSize: 15px
    fontWeight: 500
  label:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: 600
    letterSpacing: 0.14em
rounded:
  sm: 10px
  md: 16px
  pill: 999px
spacing:
  xs: 8px
  sm: 16px
  md: 24px
  lg: 40px
  xl: 64px
  section: 112px
components:
  button-primary:
    backgroundColor: "{colors.text}"
    textColor: "{colors.bg}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 22px
  button-accent:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-contrast}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 22px
  button-ghost:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.text}"
    typography: "{typography.button}"
    rounded: "{rounded.pill}"
    padding: 12px 22px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  card-secondary-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
  label-eyebrow:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.muted}"
    typography: "{typography.label}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: 14px 16px
  divider:
    backgroundColor: "{colors.border}"
    height: 1px
  link-accent:
    backgroundColor: "{colors.bg}"
    textColor: "{colors.accent-ink}"
  status-success:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.md}"
    padding: 20px 24px
  status-error:
    backgroundColor: "{colors.error-soft}"
    textColor: "{colors.error-ink}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  status-warning:
    backgroundColor: "{colors.warning-soft}"
    textColor: "{colors.warning-ink}"
    rounded: "{rounded.md}"
    padding: 16px 20px
  visual-dark:
    backgroundColor: "{colors.dark}"
    textColor: "{colors.white}"
    rounded: "{rounded.md}"
  visual-dark-frame:
    backgroundColor: "{colors.dark-border}"
    height: 1px
---

<!--
  Charte de pragma4.com, établie à partir de assets/styles.css (novembre 2026).
  Les tokens CSS appliqués sont dans :root de assets/styles.css et de
  formation/snowball/assets/formation.css : toute modification ici doit y être reportée (voir SOURCES.md).
  Vérifier : npx @google/design.md lint DESIGN.md
-->

## Overview

Cabinet de conseil en IA pour PME et ETI, ton sobre et concret. L'interface reprend les codes
d'un site éditorial premium : beaucoup d'air, fond chaud cassé, typographie Poppins affirmée,
un seul vert lumineux réservé à l'action. L'impression recherchée : sérieux, clair, humain, pas « startup IA » tape-à-l'œil.

**Périmètre : cette charte s'applique à TOUS les supports Pragma4**, sans exception : le site pragma4.com,
la formation Snowball, le cockpit de suivi de projet (cockpit.pragma4.com et sous-domaines clients),
et tous les documents (PDF, présentations PowerPoint, documents Word, pages HTML, emails).
Mêmes couleurs, même police, mêmes formes. Les déclinaisons par support sont dans la section Components.

## Colors

- **bg / surface :** fond chaud cassé (#F3F2EF) et cartes légèrement plus claires. Pas de blanc pur en fond de page.
- **primary / text :** quasi-noir bleuté (même valeur, `primary` pour les outils) pour titres et texte. **muted** pour le texte secondaire et les libellés.
- **accent (#2BC77A) :** vert de marque, uniquement en **fond** (bouton accent, pastilles, focus). Jamais pour du texte sur fond clair : contraste insuffisant.
- **accent-ink (#117A49) :** la version texte du vert (liens, numéros, élément de menu actif, survol du menu).
  Contraste 4,8:1 sur `bg` (AA). Ancienne valeur #138A52 abandonnée le 2026-11-30 (3,9:1).
- **accent-soft :** fond des messages de succès et des états ouverts.
- **dark :** fonds des visuels animés (diagramme du Noyau, ADN), avec texte et traits blancs.
- **error-ink / error-soft :** messages d'erreur, montants négatifs, risques élevés.
- **warning-ink / warning-soft :** états « attention » (en attente, prospect, risque moyen, invitation non acceptée).
  Ajouté le 2026-11-30 pour le cockpit. Aucun autre orange autorisé.
- **Graphiques :** série principale `accent`, puis `text`, `muted`, `border`. Pas de couleur hors charte.

## Typography

Poppins (Google Fonts, graisses 300 à 700) pour tout le site. Titres serrés (letter-spacing négatif),
graisse 700 pour H1/H2, 600 pour H3. Les tailles de titres sont fluides en CSS (`clamp()`) :
les valeurs ci-dessus sont les maximums desktop (H1 de 40 à 76 px, H2 de 28 à 42 px, chapô de 17 à 21 px).
Libellés « eyebrow » en capitales espacées, 12 px, au-dessus des titres de section.

## Layout

Conteneur de 1200 px max, marges latérales de 24 px. Navbar collante de 72 px, translucide avec flou.
Sections très aérées (hero : 112 px en haut). Ruptures responsive principales à 900, 640 et 560 px.

## Elevation & Depth

Pas d'ombres portées sur les cartes : la profondeur vient du contraste bg/surface et des bordures fines (#E0DDD6).
Seule exception : une fenêtre modale au-dessus d'un voile sombre peut porter une ombre pour s'en détacher.

## Shapes

Boutons en pilule (999 px). Cartes, visuels et messages : 16 px. Champs de formulaire : 10 px.

## Motion & Micro-interaction

Sobre : survol des boutons = légère transparence + 1 px vers le haut (0,2 s). Apparition des sections au scroll
(fondu + 24 px, 0,6 s). Défilement continu des bandeaux (logos, secteurs). Respecter `prefers-reduced-motion` sur toute nouvelle animation.

## Voice & Content Strategy

Trois langues, toujours synchronisées : FR (défaut, racine), EN (`/en/`), PT-PT (`/pt/`, portugais du Portugal, jamais brésilien).
Vouvoiement en français. Phrases courtes, concrètes, orientées résultat. Verbes d'action sur les boutons.
Toute nouvelle page : titres, canonical, hreflang, Open Graph et `sitemap.xml` mis à jour dans les trois langues.

## Components

- **Boutons** → `button-primary` (fond texte, action principale), `button-accent` (vert, à réserver à l'appel à l'action clé), `button-ghost` (bordure fine)
- **Cartes** → `card`, `card-secondary-text`
- **Libellés de section** → `label-eyebrow`
- **Formulaires** → `input` (focus : contour 2 px accent), `status-success`, `status-error`
- **Liens fléchés** → `link-accent`
- **Visuels animés** → `visual-dark`, `visual-dark-frame`
- **Séparateurs** → `divider`
- **Documents (PDF, PPTX, DOCX)** → fond `bg` ou blanc pour l'impression, titres Poppins 700 en `text`,
  libellés `label-eyebrow`, vert `accent` en aplat (barres, pastilles, puces) et `accent-ink` pour les textes verts.
  Poppins intégrée ou installée ; repli : Segoe UI puis Arial. Logo : `assets/logo/` (horizontal en en-tête).
- **Statuts** → `status-success`, `status-warning`, `status-error`
- **Cockpit** (Next.js + Tailwind, dépôt `PRAGMA4_Outil_Offre`) → mêmes composants que le site ; tokens exposés en classes
  Tailwind dans `src/app/globals.css` : `brand`, `brand-ink`, `brand-soft`, `ink`, `ink-2`, `muted`, `line`, `paper`,
  `surface`, `danger*`, `warning*`, `rounded-field` (10 px), `rounded-card` (16 px). Palettes Tailwind par défaut interdites.

## Do's and Don'ts

- Do : un seul bouton `button-accent` visible par écran.
- Do : passer par les variables CSS (`var(--accent)`, `var(--radius)`…), jamais de valeur en dur dans une nouvelle règle.
- Do : décliner toute modification de texte ou de structure en FR, EN et PT.
- Don't : vert `accent` pour du texte ou une icône seule sur fond clair (utiliser `accent-ink`).
- Don't : nouvelle police, nouvelle teinte de vert, ou ombres portées sans mise à jour de cette charte.
- Don't : visuels sombres ailleurs que dans les illustrations animées.
