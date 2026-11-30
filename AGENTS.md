# Consignes pour les agents (Claude Code, OpenCode)

Site statique trilingue FR / EN / PT-PT publié sur GitHub Pages (pragma4.com).
Toute modification de texte ou de structure se fait dans les trois langues.

<!-- garde-charte:debut -->
## Interface et charte

- La charte du projet est dans `DESIGN.md`. Elle prime sur toute préférence esthétique.
- Pour toute création ou modification d'interface, utilise le skill `garde-charte`
  avant de coder et avant de conclure.
- Avant de demander où se trouve une source (logo, styles, contenu, outil, webhook…),
  lis `SOURCES.md`. Tiens-le à jour dans le même commit quand une source change.
- Aucune couleur, police, taille ou espacement en dur hors des tokens de `DESIGN.md`.
- Réutilise les composants existants avant d'en créer de nouveaux.
- Avant de dire qu'un écran est terminé : `npx @google/design.md lint DESIGN.md`,
  `npx impeccable detect <dossier>`, puis vérification visuelle (Playwright) en desktop et mobile.
<!-- garde-charte:fin -->
