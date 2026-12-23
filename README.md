# sakina-design-system

Maquettes statiques (données fictives) et design system de Sakina, servant de référence pour l'implémentation Flutter.

## Ouvrir les pages

Les icônes sont lues depuis `icons/*.svg` via un masque CSS (et les composants partagés depuis `design-system.html`), que les navigateurs bloquent en `file://`. Servir le dossier :

```sh
python3 -m http.server 8000
```

puis ouvrir http://localhost:8000.

## Pages

- [Écrans](index.html) : 23 maquettes statiques (390 × 844) organisées par parcours de navigation
- [Design system](design-system.html) : tokens, typographie, composants partagés et marqueurs
- [Logos](logos.html) : déclinaisons du logo Sakina
- [Icônes](icons.html) : bibliothèque d'icônes SVG

## Parcours dans `index.html`

1. [Connexion et première utilisation](index.html#parcours-connexion) (01–06)
2. [Carte et menu](index.html#parcours-carte) (07, 07b)
3. [Itinéraires](index.html#parcours-itineraires) (08, 08b, 09)
4. [Signalement : avec l’assistant ou manuel](index.html#parcours-assistant-signalement) (15 avec l’assistant, 10 manuel)
5. [Alerte](index.html#parcours-alerte) (11–14)
6. [Lieux de confiance](index.html#parcours-lieux) (16–17)
7. [Mes proches](index.html#parcours-proches) (18)
8. [Profil et confidentialité](index.html#parcours-profil) (19–21)
