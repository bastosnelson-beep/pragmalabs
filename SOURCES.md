# Sources du projet : pragma4.com

> Registre tenu à jour par l'agent (skill `garde-charte`) et par l'équipe.
> Règle : on cherche ici AVANT de demander où se trouve une source, et on met ce fichier
> à jour dans le même commit que le changement qui déplace ou remplace une source.
> Jamais de secret ici : on indique où il est stocké, pas sa valeur.

## Identité visuelle
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Charte (tokens + règles) | `DESIGN.md` | 2026-11-30 | Fait foi. Lint : `npx @google/design.md lint DESIGN.md` |
| Tokens CSS appliqués (site) | `assets/styles.css` (bloc `:root`) | 2026-11-30 | Doit rester identique à DESIGN.md |
| Tokens CSS appliqués (formation) | `formation/snowball/assets/formation.css` (bloc `:root`) | 2026-11-30 | Copie des tokens du site : toute modif à reporter ici aussi |
| Logos | `assets/logo/` (`pragma4-logo.svg`, `-horizontal.svg`, `-icon.svg`, `-wordmark.svg`) | 2026-11-30 | Navbar : version horizontale, 54 px de haut (44 px < 420 px) |
| Police | Poppins via Google Fonts (`<link>` dans le `<head>` de chaque page) | 2026-11-30 | Site : graisses 300 à 700 ; formation : 400 à 700 |
| Images Open Graph | `assets/og/pragma4-og-{fr,en,pt}.jpg` | 2026-11-30 | 1200×630 |
| Pictos services | `assets/img/services/*.svg` | 2026-11-30 | |
| Visuels piliers | `assets/img/pillars/` | 2026-11-30 | SVG déclinés par langue (`-en`, `-pt`) |
| Photos secteurs | `assets/img/industries/` | 2026-11-30 | |
| Animations | `assets/noyau.js` (diagramme du Noyau), `assets/adn.js` (ADN) | 2026-11-30 | Chargés sur les pages d'accueil FR / EN / PT |
| Outil de design externe | Aucun connu | 2026-11-30 | À compléter si Figma / Canva / kit de marque |

## Contenus et langues
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Pages FR (défaut) | racine : `index`, `services`, `contact`, `confidentialite`, `confirmation`, `desinscription` | 2026-11-30 | |
| Pages EN | `en/` : `index`, `services`, `contact`, `privacy`, `confirm`, `unsubscribe` | 2026-11-30 | |
| Pages PT-PT | `pt/` : `index`, `servicos`, `contacto`, `privacidade`, `confirmacao`, `cancelar-subscricao` | 2026-11-30 | `pt/contact.html`, `pt/services.html` = redirections à conserver |
| Bandeau de langue | `assets/script.js` | 2026-11-30 | Propose la langue du navigateur, sans redirection auto |
| SEO | `sitemap.xml` (hreflang fr / en / pt-PT), `robots.txt` | 2026-11-30 | Mettre à jour le sitemap à chaque nouvelle page |
| Formation Snowball | `formation/snowball/` (`index.html`, `lecons/`, `fichiers/*.zip`, `en/`) | 2026-11-30 | Habillage : `formation/snowball/assets/formation.css` et `contenu.css` |
| Doc générale du site | `README.md` | 2026-11-30 | Section « Personnaliser le style » corrigée le 2026-11-30 |

## Technique et données
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Formulaire contact | `assets/script.js` → webhook n8n `pragmalabs-contact` (instance n8n cloud) | 2026-11-30 | Pièces jointes envoyées en `attachment_1`, `attachment_2` |
| Newsletter (inscription) | Pied de page (`data-endpoint`) → webhook n8n `pragma4-newsletter` → Supabase `newsletter_subscribers` | 2026-11-30 | Double opt-in, voir README |
| Newsletter (confirmation) | Pages de confirmation → webhook n8n `pragma4-newsletter-confirm` | 2026-11-30 | Confirmation au clic, jamais à l'ouverture du lien |
| Nettoyage newsletter | Workflow n8n « Pragma4 - Newsletter nettoyage quotidien » | 2026-11-30 | Supprime les non confirmés après 7 jours |
| Prise de rendez-vous | Cal.com : événements 15 min et 30 min (compte `pragma4-contact-…`) | 2026-11-30 | |
| Mesure d'audience | `TRACK_URL` dans `assets/script.js` | 2026-11-30 | Vide pour l'instant : suivi désactivé |
| Validation des téléphones | `assets/vendor/libphonenumber-max.js` | 2026-11-30 | Licence dans `assets/vendor/` |
| Identifiants n8n / Supabase | Dans n8n (credentials) et dans le projet Supabase | 2026-11-30 | Ne jamais les copier ici ni dans le code |

## Hébergement et déploiement
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Dépôt | GitHub `bastosnelson-beep/pragmalabs`, branche `main` | 2026-11-30 | |
| Hébergement | GitHub Pages, domaine `pragma4.com` (`CNAME`) | 2026-11-30 | URL sans extension : `/x` sert `x.html` |
| Fichiers internes exclus de la publication | `_config.yml` (`exclude`) | 2026-11-30 | DESIGN.md, SOURCES.md, AGENTS.md, CLAUDE.md… |
| Vérification Bing | `BingSiteAuth.xml` | 2026-11-30 | Ne pas supprimer |
| Contrôle de la charte en CI | `.github/workflows/charte.yml` | 2026-11-30 | |

## Sources périmées et pièges
- 2026-11-30 : `README.md` décrivait d'anciens tokens (fond #FAFAFA, accent bleu #2060DF, police Inter). La source qui fait foi est `DESIGN.md` / `assets/styles.css` (vert #2BC77A, Poppins). README corrigé.
- 2026-11-30 : les tokens existent en double (`assets/styles.css` et `formation/snowball/assets/formation.css`). Toujours modifier les deux.
- 2026-11-30 : la structure décrite dans le README (« Structure ») ne liste pas `services`, la formation ni les pages newsletter. Se fier à ce registre.

## Journal des décisions
- 2026-11-30 : mise en place de la charte agents (`DESIGN.md` + skill `garde-charte` + registre `SOURCES.md`), pour Claude Code et OpenCode.

## Questions ouvertes
- Contraste : `accent-ink` #138A52 fait 3,9:1 sur le fond (minimum AA : 4,5:1) et sert aux liens et aux messages de succès. Proposition : #117A49 (4,8:1). À valider avant de modifier les deux feuilles de styles.
- Contraste : le survol des liens de menu passe en `accent` #2BC77A (2,0:1 sur le fond). Proposition : `accent-ink`.
- `cockpit.pragma4.com` est lié depuis le site : à quoi sert-il, et a-t-il sa propre charte ?
