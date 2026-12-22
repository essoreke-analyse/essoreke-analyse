# Bonjour, moi c'est Essoréké

**Data Analyst · Chargée d'études statistiques · Data Scientist junior**<br>
Double compétence **statistique** et **banque-assurance** · **disponible immédiatement, en CDI ou en CDD d'au moins 6 mois**

Diplômée de deux masters : **Études économiques et statistiques** (Université Lumière Lyon 2) et **Analyse quantitative et marketing de l'assurance** (Institut du Risque et de l'Assurance, Le Mans Université). J'aime les projets qui partent d'une question métier et finissent par une décision chiffrée.

[Portfolio](https://essoreke-analyse.github.io/) · [LinkedIn](https://www.linkedin.com/in/essor%C3%A9k%C3%A9-kiheou-93996541b) · essorekekiheou@gmail.com

---

## Expérience

**Ingénieure en modélisation statistique et analyse prédictive** · stage de fin d'études, M-extend (Rennes), févr. à juil. 2026<br>
Amélioration de l'algorithme de prévision à 18 mois des ventes de chargeurs frontaux agricoles : fiabilisation des scripts et des données (Python, SQL), sélection des variables, conception, développement et comparaison de modèles de séries temporelles et de machine learning, exécutions automatisées sous Linux, restitution aux équipes décisionnelles et documentation technique.

**Chargée d'études statistiques** · bénévolat, Secours Catholique d'Eure-et-Loir, depuis sept. 2026<br>
Diagnostic des besoins sociaux de 9 zones à partir de 6 sources publiques (INSEE, CAF) analysées en R, score de besoin testé sous 5 hypothèses, rapport Quarto pour orienter l'action locale.

---

## Projets

### 🛍️ [E-commerce : ventes, fidélisation et prévision](https://github.com/essoreke-analyse/ventes-olist)
Chaîne complète sur 98 207 commandes Olist : chargement contrôlé dans PostgreSQL, nettoyage et 38 tests avec dbt, tableau de bord Power BI en six pages, prévision des ventes à 14 jours validée sur des semaines jamais vues, journal d'exécution de chaque traitement.
**Résultat :** une livraison en retard fait passer la note des clients de 4,3 à 2,3, et 97 % des clients n'achètent qu'une fois.
`PostgreSQL` `dbt` `Power BI` `Python` `LightGBM`

### 🛣️ [Accidents de la route : qu'est-ce qui rend un accident mortel ?](https://github.com/essoreke-analyse/accidents-routiers)
Données officielles ONISR 2021-2025 chargées dans BigQuery et transformées avec dbt, régression logistique sur 618 983 usagers, tableau de bord Power BI pour un conseil départemental.
**Résultat :** à autres facteurs égaux, la cote d'être tué est multipliée par 5,6 pour un piéton ; AUC de 0,84 sur l'année 2025 tenue à l'écart.
`BigQuery` `dbt` `Python` `Power BI`

### 🧓 [Assurance dépendance : tarifer une rente avec les lois QalyDays](https://github.com/essoreke-analyse/dependance-qalydays)
Reprise critique de mon mémoire de Master 2 : six erreurs de méthode identifiées et corrigées une par une, puis modèle multi-états mensuel en SAS IML, avec contrôles et sensibilités.
**Résultat :** prime pure d'environ 460 € par an à 60 ans pour 1 000 € de rente mensuelle ; la durée passée en dépendance est l'hypothèse qui pèse le plus.
`SAS IML` `Python` `actuariat`

### 🚗 [Sinistralité et tarification en assurance auto](https://github.com/essoreke-analyse/powerbi-insurance-profitability-analysis)
Tableau de bord Power BI sur 678 000 contrats : segments de risque sous-tarifés, contrôles de crédibilité statistique, modélisation d'une prime pure (GLM de Poisson et Gamma).
**Résultat :** grille testée sur 20 % de contrats jamais vus, sinistres couverts à 1,6 % près.
`Power BI` `DAX` `Python` `GLM`

### 💳 [Détection de la fraude à la carte bancaire](https://github.com/essoreke-analyse/card-fraud-detection)
Score de fraude sur 1,85 million de transactions simulées : contrôle qualité des données en SQL, indicateurs de comportement en SQL et PySpark, 7 modèles comparés, seuil d'alerte choisi selon les coûts, explication des alertes (SHAP), suivi de stabilité (PSI) et tableau de bord Power BI.
**Résultat :** 95 % des fraudes arrêtées avec une douzaine d'alertes par jour.
`Python` `SQL` `PySpark` `LightGBM` `Power BI`

### 📞 [Churn télécom : qui contacter, et combien ça rapporte](https://github.com/essoreke-analyse/telecom-churn-retention)
Prédiction des résiliations transformée en décision de campagne de fidélisation : validation croisée imbriquée, analyse de rentabilité selon les hypothèses.
**Résultat :** en contactant 12 % des clients, on touche 66 % des départs, avec une campagne rentable dans tous les scénarios testés.
`Python` `scikit-learn` `gradient boosting`

### 🛒 [Promotions et prix en grande distribution](https://github.com/essoreke-analyse/promo-pricing-analytics)
Analyse de l'effet des promotions et des prix : élasticités-prix, gain et retour sur investissement des promotions, prévision des ventes LightGBM validée par back-test, application Streamlit et assistant IA évalué sur 20 questions.
`Python` `LightGBM` `Streamlit` `économétrie`

### 📊 [Corrélation n'est pas causalité : le paradoxe de Simpson à Berkeley](https://github.com/essoreke-analyse/berkeley-correlation-causalite)
Pourquoi les femmes semblent moins admises à Berkeley en 1973 alors qu'elles le sont plus souvent dans 4 départements sur 6 : khi-deux, régression logistique, test de Cochran-Mantel-Haenszel.
`R` `ggplot2` `R Markdown`

---

## Compétences

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=database&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![SAS](https://img.shields.io/badge/SAS-75AADB?style=for-the-badge&logo=sas&logoColor=white)
![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-867DB3?style=for-the-badge&logo=microsoft&logoColor=white)

- **Modélisation** : régression, GLM, classification et scoring, machine learning, séries temporelles, modèles multi-états
- **Méthode** : validation dans le temps, choix de seuils selon les coûts, explicabilité, tests de robustesse, suivi de la stabilité des modèles
- **Assurance** : analyse actuarielle et tarification (certification SAS Insurance & Economic Analytics)
- **Données** : extraction, contrôle qualité, préparation et modélisation des données (SQL, PostgreSQL, BigQuery, dbt, DuckDB, Spark)
- **Restitution** : tableaux de bord Power BI, notes de synthèse et documentation compréhensibles par le métier

---

## Ce que je cherche

Un poste de **Data Analyst**, **Chargée d'études statistiques** ou **Data Scientist junior**, en banque, en assurance, dans le conseil ou dans la statistique publique, pour mettre la donnée au service de décisions concrètes.
