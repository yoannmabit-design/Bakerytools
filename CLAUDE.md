# Bakerytools — ERP de la boulangerie

Recettes, ingrédients, coûts, production. Mode d'emploi : `README.md` du dépôt `Bakertool`. Interface en français.

## Règles critiques (communes aux dépôts de la boulangerie)

- Quatre dépôts partagent le même projet Firebase `bakertools-ae124`, région `asia-southeast1` : `yoannthebaker` (boutique), `Bakertool` (admin), `Bakerytools` (ERP), `bakery-functions` (fonctions Cloud). Toute modification de la base peut toucher les autres.
- Vérifier le dépôt et le nom du fichier avant d'enregistrer.
- Avant d'écrire dans Firestore : relire le document et conserver les champs que la page ne gère pas.
- Un produit s'identifie par son code (`BUT-CRO`, `PAI-BAG`), jamais par son nom.
- Ne jamais lancer `firebase deploy` sans `--only`. Les règles Firestore et Storage se publient à la main dans la console Firebase.
- Aucune clé secrète ni donnée client dans ce dépôt : il est public.
- Signaler un problème de structure avant de le contourner.

## Propre à ce dépôt

- L'appli est dans `index.html`. Firebase compat 9.22.0, syntaxe `db.collection()`. Ne pas y mélanger le SDK modulaire de la boutique.
- Le stock des produits finis vit dans `boutique_produits.stock`, partagé avec la boutique et l'admin. Le modifier avec `increment`, jamais en réécrivant une valeur lue plus tôt.
- Les ingrédients se déduisent à la pesée, au tardif et à la fabrication. La clôture de la journée n'en déduit aucun : ne pas les compter deux fois.
- Le filtre de recherche ne change jamais les totaux financiers.
- `promo.js` est une copie de celui de la boutique : la garder identique.
- Après une modification d'un fichier mis en cache, augmenter `VERSION` dans `sw.js`.

## Style de code

- HTML et JavaScript simples : pas de framework, de TypeScript ni de bundler.
- Code lisible et modifiable par Yoann seul, avec des commentaires qui expliquent le pourquoi.
- Livrer des fichiers complets, une modification testable à la fois.
- Répondre en français.
