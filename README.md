# boutique-react

Mini-boutique réalisée avec React et TypeScript (atelier 2).

## Fonctionnalités

- Catalogue de produits avec prix en F CFA
- Produit épuisé non sélectionnable
- Ajout et retrait d'articles du panier
- Calcul du total et du nombre d'articles
- Recherche par nom et filtre par catégorie

## Lancer le projet

```bash
npm install
npm run dev
```

## Comparaison des deux ateliers

**1. Réaffichage**
Dans l'atelier 1, il faut appeler `afficherPanier()` et `afficherCatalogue()` après les changements. Dans l'atelier 2, on ne les appelle jamais : React met l'écran à jour quand l'état change.

**2. Fichiers identiques**
`types.ts`, `catalogue.ts`, `outils.ts` et `panier.ts`, car ils contiennent des données et des calculs, sans code d'affichage.

**3. Avantage et difficulté**
Avantage : l'écran se met à jour automatiquement.
Difficulté : transmettre les fonctions d'un composant à l'autre.

## Lien

https://github.com/Fama-SARR/boutique-react/commits/main/