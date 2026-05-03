# Column Access Pattern

## Fonctionnalité

Ce sentinel garantit un accès cohérent aux colonnes des DataFrames à travers tous les modules. Il s'inscrit dans la phase de Structure en validant la présence des colonnes critiques dans les DataFrames. Le signal est directionnel (structurel) et ne produit jamais de direction explicite (bullish/bearish) car il ne détecte pas de tendance, mais assure l'intégrité des données.

## Aspects techniques

- Type de sentinel : structurel
- Inputs : DataFrames, noms de colonnes, valeurs par défaut, types attendus
- Outputs : Valeurs des colonnes (scalaires ou séries), confiance implicite (1.0 si colonnes présentes)
- Logique principale : Vérification de l'existence des colonnes, coercition de type, retour de valeur par défaut en cas d'erreur
- Dependances internes : Aucune (traite directement les DataFrames)
- Paramètres de tuning : default (valeur par défaut), dtype (type attendu)
- Timeframes supportés : Non spécifié