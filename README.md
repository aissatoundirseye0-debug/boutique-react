# boutique-react

Mini-boutique en React et TypeScript : catalogue, recherche, filtre et panier.

```bash
npm install
npm run dev
```

## Comparaison des deux ateliers

1. Atelier 1 : 3 appels à afficherPanier() et 1 à afficherCatalogue(), plus 2 écouteurs. Atelier 2 : aucun.
2. types.ts, catalogue.ts, outils.ts et panier.ts sont identiques, car ils contiennent des données et des calculs, sans affichage.
3. Avantage : la page se met à jour automatiquement. Difficulté : bien placer les composants et leurs props.