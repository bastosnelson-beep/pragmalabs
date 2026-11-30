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
| Tokens appliqués (cockpit) | `PRAGMA4_Outil_Offre` → `src/app/globals.css` (bloc `@theme`, classes Tailwind) | 2026-11-30 | Toute modif de la charte ici doit y être reportée, ainsi que dans sa copie de DESIGN.md |
| Tokens CSS appliqués (formation) | `formation/snowball/assets/formation.css` (bloc `:root`) | 2026-11-30 | Copie des tokens du site : toute modif à reporter ici aussi |
| Logos | `assets/logo/` (`pragma4-logo.svg`, `-horizontal.svg`, `-icon.svg`, `-wordmark.svg`) | 2026-11-30 | Navbar : version horizontale, 54 px de haut (44 px < 420 px) |
| Police | Poppins via Google Fonts (`<link>` dans le `<head>` de chaque page) | 2026-11-30 | Site : graisses 300 à 700 ; formation : 400 à 700 |
| Images Open Graph | `assets/og/pragma4-og-{fr,en,pt}.jpg` | 2026-11-30 | 1200×630 |
| Pictos services | `assets/img/services/*.svg` | 2026-11-30 | |
| Visuels piliers | `assets/img/pillars/` | 2026-11-30 | SVG déclinés par langue (`-en`, `-pt`) |
| Photos secteurs | `assets/img/industries/` | 2026-11-30 | |
| Animations | `assets/noyau.js` (diagramme du Noyau), `assets/adn.js` (ADN) | 2026-11-30 | Chargés sur les pages d'accueil FR / EN / PT |
| Planches de marque (référence) | Google Drive du compte pragma4.com : « Partagé avec moi » > BRANDING > « 1-LATEST - Pragma4-Branding-Assets » > planches | 2026-11-30 | Non vérifié depuis le dépôt ; DESIGN.md reste la référence pour le code |
| Charte des documents (PDF, PPTX, DOCX, HTML, emails) | `DESIGN.md` (Overview « Périmètre » + Components « Documents ») et skill `pragma4-brand` du compte Claude | 2026-11-30 | Même charte que le site, sans exception |

## Contenus et langues
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Pages FR (défaut) | racine : `index`, `services`, `contact`, `confidentialite`, `confirmation`, `desinscription` | 2026-11-30 | |
| Pages EN | `en/` : `index`, `services`, `contact`, `privacy`, `confirm`, `unsubscribe` | 2026-11-30 | |
| Pages PT-PT | `pt/` : `index`, `servicos`, `contacto`, `privacidade`, `confirmacao`, `cancelar-subscricao` | 2026-11-30 | `pt/contact.html`, `pt/services.html` = redirections à conserver |
| Bandeau de langue | `assets/script.js` | 2026-11-30 | Propose la langue du navigateur, sans redirection auto |
| SEO | `sitemap.xml` (hreflang fr / en / pt-PT), `robots.txt` | 2026-11-30 | Mettre à jour le sitemap à chaque nouvelle page |
| Formation Snowball (publiée) | `formation/snowball/` (`index.html`, `lecons/`, `fichiers/*.zip`, `en/`) | 2026-11-30 | Habillage : `formation/snowball/assets/formation.css` et `contenu.css` (Tailwind compilé) |
| Formation Snowball (source de travail) | Dossier local `C:\Workspace_AI\Audeon\formation-snowball` | 2026-11-30 | Les modifs y sont faites puis republiées sur ce dépôt. FR + EN obligatoires |
| Doc générale du site | `README.md` | 2026-11-30 | Section « Personnaliser le style » corrigée le 2026-11-30 |

## Technique et données
| Sujet | Source à jour | Vérifié le | Notes |
|---|---|---|---|
| Formulaire contact | `assets/script.js` → webhook n8n `pragmalabs-contact` (instance n8n cloud) | 2026-11-30 | Pièces jointes envoyées en `attachment_1`, `attachment_2` |
| Newsletter (inscription) | Pied de page (`data-endpoint`) → webhook n8n `pragma4-newsletter` → Supabase `newsletter_subscribers` | 2026-11-30 | Double opt-in, voir README |
| Newsletter (confirmation) | Pages de confirmation → webhook n8n `pragma4-newsletter-confirm` | 2026-11-30 | Confirmation au clic, jamais à l'ouverture du lien |
| Nettoyage newsletter | Workflow n8n « Pragma4 - Newsletter nettoyage quotidien » | 2026-11-30 | Supprime les non confirmés après 7 jours |
| Cockpit de suivi de projet | `https://cockpit.pragma4.com` (lien « Espace projets » de la navbar, FR / EN / PT) | 2026-11-30 | Même charte que le site et la formation, à l'identique. Prévu : HTML + modèle Excel trilingue, un sous-domaine par client, 3 groupes d'accès |
| Cockpit : code source | GitHub `bastosnelson-beep/PRAGMA4_Outil_Offre` (Next.js + Supabase, privé) | 2026-11-30 | Charte copiée dans son `DESIGN.md`, tokens dans `src/app/globals.css`, registre propre `SOURCES.md` |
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
- 2026-11-30 : `contenu.css` (formation) est un Tailwind **compilé** : le vert texte a été corrigé directement dedans (#117A49). Si la source locale (`formation-snowball`) n'est pas corrigée aussi, la prochaine compilation remettra l'ancien #138A52.

## Journal des décisions
- 2026-11-30 : mise en place de la charte agents (`DESIGN.md` + skill `garde-charte` + registre `SOURCES.md`), pour Claude Code et OpenCode.
- 2026-11-30 : `accent-ink` passe de #138A52 (3,9:1) à #117A49 (4,8:1, AA) sur le site, la formation (CSS, Tailwind compilé, icônes du Noyau) et DESIGN.md.
- 2026-11-30 : survol des liens du menu en `accent-ink` au lieu de `accent` (2,0:1), sauf le bouton de langue actif (pastille sombre).
- 2026-11-30 : une seule charte pour tous les supports Pragma4 : site, formation Snowball, cockpit, et documents PDF / PowerPoint / Word / HTML.

- 2026-11-30 : cockpit aligné sur la charte (PR #15 de `PRAGMA4_Outil_Offre`) ; ajout du token « attention » (`warning-ink` #8F5600 / `warning-soft` #FDF3E1) à la charte de référence.

## Questions ouvertes
- Formation : reporter #117A49 dans la configuration Tailwind de la source locale `formation-snowball` avant la prochaine compilation.
- Mobile 390 px : le bandeau de langue (`.lang-banner`, `assets/script.js` + `assets/styles.css`) écrase son texte sur 5 lignes. Défaut d'origine, à corriger.
