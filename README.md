## Portfolio - Lynda HOUNDJI

Projets réalisés dans le cadre de ma formation en analyse de données (Master 1 MIAGE, Université de Rennes), à l'appui de ma recherche d'alternance en tant que Data Analyst. Chaque projet s'appuie sur un dataset réel, traité comme une vraie problématique métier posée par un interlocuteur (gérant, équipe, client).

---

# [Projet 1 - Analyse e-commerce : SQL & nettoyage de données](https://github.com/lyhoundji/Portfolio/tree/main/Projet1)

![Bannière du projet](banners/projet1_banner.png)

## Mise en situation

Le gérant d'une boutique en ligne exporte régulièrement ses données de vente depuis son système de commande, mais cet export n'a jamais été vérifié ni nettoyé : dates dans des formats différents, prix parfois saisis en texte, quantités négatives, catégories incohérentes, doublons de commandes... Avant de pouvoir répondre à ses questions sur l'activité de sa boutique, il faut d'abord rendre ces données fiables.

## Compétences
* Concevoir un schéma de base de données relationnelle à partir d'un export plat
* Identifier et corriger des problèmes de qualité de données (valeurs manquantes, incohérences de format, doublons, valeurs aberrantes) en SQL
* Traduire des questions business en requêtes SQL (agrégations, fonctions de fenêtre, CTE)

## Outils
PostgreSQL, DBeaver, SQLite

---

# [Projet 2 - Marché immobilier en Ille-et-Vilaine : exploration Python & data storytelling](https://github.com/lyhoundji/Portfolio/tree/main/Projet2)

![Bannière du projet](banners/projet2_banner.png)

## Mise en situation

Une agence immobilière implantée à Rennes veut objectiver son discours commercial. Ses conseillers s'appuient aujourd'hui sur leur intuition du marché, mais les clients arrivent de plus en plus informés et demandent des chiffres. L'agence dispose d'une source fiable et publique, les Demandes de Valeurs Foncières (DVF) publiées par l'État, qui recensent toutes les ventes immobilières. Elle a besoin d'une analyse claire du marché de l'Ille-et-Vilaine pour appuyer ses conseils.

## Compétences
* Préparer et nettoyer un dataset open data volumineux avec pandas (types, valeurs manquantes, valeurs aberrantes, filtrage du périmètre pertinent)
* Mener une analyse exploratoire : distributions, comparaisons entre groupes, corrélations, évolution temporelle
* Construire des visualisations soignées avec matplotlib
* Réaliser une visualisation cartographique (carte choroplèthe) en croisant des données tabulaires et des données géographiques
* Pratiquer le data storytelling : structurer un notebook comme un récit qui répond à des questions business, pas comme une suite de graphiques

## Outils
Python (pandas, matplotlib, geopandas), Jupyter Notebook

---

# [Projet 3 - Marché immobilier en Ille-et-Vilaine : dashboard Power BI](https://github.com/lyhoundji/Portfolio/tree/main/Projet3)

![Bannière du projet](banners/projet3_banner.png)

## Mise en situation

L'analyse du projet 2 a donné à l'agence rennaise une vue d'ensemble du marché. Mais en rendez-vous, un client demande rarement le prix médian du département : il veut savoir ce que vaut une maison à Betton ou un appartement à Saint-Malo. Les conseillers ont besoin d'un tableau de bord qu'ils peuvent filtrer eux-mêmes, par commune, type de bien, surface et période, sans repasser par un analyste.

## Compétences
* Traduire un besoin métier en indicateurs et en maquette
* Préparer les données avec Power Query et construire un modèle en étoile
* Écrire des mesures DAX (médiane, évolution annuelle, comparaison au département)
* Concevoir un dashboard interactif pour des utilisateurs non techniques
* Contrôler les résultats en les comparant à ceux du projet 2

## Outils
Power BI Desktop, Power Query, DAX
