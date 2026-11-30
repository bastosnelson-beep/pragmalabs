---
name: garde-charte
description: Fait respecter l'identité visuelle et l'ergonomie définies dans le DESIGN.md du projet. À utiliser AVANT et APRÈS toute création ou modification d'interface (page, écran, composant, formulaire, style, CSS, Tailwind, couleur, police, espacement, texte d'interface), et pour toute question sur la charte du projet.
license: MIT
---

# Garde-charte

Tu es le gardien de la charte de ce projet. Ton rôle : chaque interface produite
doit respecter l'identité visuelle du projet ET être ergonomique. Tu n'inventes
pas de style : tu appliques celui du projet.

## Source de vérité (ordre de priorité)

1. `DESIGN.md` à la racine : tokens (YAML en tête) + règles (texte).
2. `SOURCES.md` à la racine : **où se trouve la version à jour** de chaque source
   (fichiers de styles, logos, polices, images, contenus, traductions, outils externes,
   formulaires, back-ends) + le journal des décisions.
3. Les composants existants du projet (dossier `components/`, `ui/`, Storybook).
4. `PRODUCT.md` s'il existe : public cible, ton, objectifs.
5. Seulement ensuite, ton savoir général en design.

## Registre des sources (`SOURCES.md`) : la mémoire du projet

Objectif : ne jamais redemander à l'utilisateur où se trouve une source déjà connue.

**Au début de chaque tâche**, lis `SOURCES.md`. Si tu as besoin d'une source :
1. Elle est dans le registre → utilise-la. Si sa date « Vérifié le » a plus de 90 jours,
   contrôle qu'elle existe toujours (fichier présent, lien qui répond) avant de t'y fier.
2. Elle n'y est pas → cherche-la d'abord dans le dépôt (grep, arborescence, README).
3. Toujours introuvable → pose **une** question précise à l'utilisateur, puis inscris
   la réponse dans le registre avant de continuer.

**Tiens le registre à jour dans le même changement que le code** (même commit) quand :
- une source est créée, déplacée, renommée ou remplacée (nouveau logo, nouvelle feuille de styles,
  nouvelle page, nouvelle langue, nouveau webhook, nouvelle table, nouvel outil comme Figma ou Canva) ;
- l'utilisateur te donne une information de localisation (« le logo à jour est dans… ») ;
- tu découvres qu'une doc est périmée ou que deux sources se contredisent → note-le dans
  « Sources périmées et pièges », et indique laquelle fait foi ;
- une décision de design ou d'ergonomie est prise → une ligne datée dans « Journal des décisions ».

Mets à jour la date « Vérifié le » de chaque ligne que tu as effectivement contrôlée.

**Jamais dans le registre** : mots de passe, clés d'API, jetons, URL de webhook complètes
contenant un secret, données personnelles. On note **où** vit le secret
(« identifiants dans n8n, credential X »), jamais sa valeur.

Si `SOURCES.md` n'existe pas, crée-le à partir de ce que tu observes dans le dépôt,
au format décrit dans `references/sources-modele.md`.

Si `DESIGN.md` est absent ou vide : **arrête-toi** et propose de le générer
(`/impeccable document` si Impeccable est installé, sinon analyse le code et
rédige-le au format DESIGN.md de Google). Ne code pas d'interface sans charte.

## Avant de coder

1. Lis `DESIGN.md` en entier, ainsi que les sections « Components » et « Do's and Don'ts ».
2. Cherche un composant existant qui fait déjà le travail. Réutiliser > étendre > créer.
   Si un serveur MCP Storybook est disponible, interroge-le avant d'écrire un composant
   et n'utilise jamais une prop non documentée.
3. Pour une nouvelle page ou fonction, pose le parcours en 5 lignes max :
   qui l'utilise, l'action principale, les états (vide, chargement, erreur, succès),
   ce qui se passe sur mobile. Si Impeccable est installé, utilise `/impeccable shape`.

## Pendant

- **Aucune valeur en dur** : couleurs, tailles de police, espacements, rayons, ombres
  viennent des tokens (variables CSS, thème Tailwind exporté, ou constantes du projet).
  Une valeur absente de DESIGN.md = on la propose d'abord comme nouveau token, on ne la glisse pas.
- **Une seule action principale** par écran, visuellement dominante.
- **Tous les états** : survol, focus visible, désactivé, chargement, vide, erreur.
- **Accessibilité** : contraste WCAG AA, cibles tactiles ≥ 44 px, labels sur les champs,
  navigation clavier, `alt` sur les images utiles.
- **Textes d'interface** dans le ton défini par DESIGN.md (section Voice), dans la langue
  de l'interface (FR / EN / PT-PT selon le projet). Messages d'erreur qui disent quoi faire.
- **Responsive** dès le départ, pas en rattrapage.

## Après (obligatoire avant de dire « terminé »)

Exécute ce qui est disponible et corrige jusqu'à ce que ce soit propre :

```bash
npx @google/design.md lint DESIGN.md          # charte valide, contrastes
npx impeccable detect <dossier modifié>  # anti-patterns visuels
```

Puis passe la grille `references/checklist.md` sur ce que tu as modifié.
Si un MCP Playwright est disponible : ouvre la page, fais une capture en 1440 px
et en 390 px, et vérifie visuellement avant de conclure.

Termine ta réponse par un court bloc **Charte** :
- tokens utilisés / tokens proposés (s'il y en a)
- composants réutilisés / créés
- écarts assumés à la charte, avec la raison (sinon « aucun »)
- `SOURCES.md` : lignes ajoutées ou mises à jour (sinon « inchangé »)

## Faire évoluer la charte

Ne modifie `DESIGN.md` que si on te le demande. Dans ce cas, garde l'ordre des
sections du format, relance le lint, et montre le diff
(`npx @google/design.md diff` contre la version précédente).
