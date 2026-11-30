# Checklist charte & ergonomie

À passer sur chaque écran ou composant modifié. Coche mentalement, corrige ce qui manque.

## Identité visuelle
- [ ] Aucune couleur, taille, espacement, rayon ou ombre en dur hors tokens
- [ ] Polices et graisses conformes à la section Typography
- [ ] Couleur d'accent réservée à ce que DESIGN.md prévoit (souvent : les actions)
- [ ] Composant existant réutilisé quand il existait
- [ ] Rendu cohérent avec les écrans voisins (même grille, mêmes marges)

## Ergonomie
- [ ] Une action principale claire, les secondaires en retrait
- [ ] Hiérarchie lisible en 3 secondes (titre → info clé → action)
- [ ] États : vide, chargement, erreur, succès, désactivé
- [ ] Formulaires : labels visibles, aide au bon endroit, erreur sous le champ, pas de reset en cas d'erreur
- [ ] Actions destructives confirmées ou annulables
- [ ] Mobile 390 px : rien ne déborde, cibles ≥ 44 px, pas de survol indispensable

## Accessibilité
- [ ] Contraste texte AA (4.5:1, 3:1 pour gros texte)
- [ ] Focus clavier visible et ordre logique
- [ ] Images utiles avec `alt`, icônes seules avec un nom accessible
- [ ] Pas d'info portée par la couleur seule

## Textes
- [ ] Ton conforme à la section Voice
- [ ] Bonne langue partout (pas de FR/EN mélangés), PT-PT et non PT-BR si portugais
- [ ] Boutons = verbe d'action précis (« Enregistrer la commande », pas « OK »)
- [ ] Textes longs testés (noms, traductions allemandes) : pas de coupure
