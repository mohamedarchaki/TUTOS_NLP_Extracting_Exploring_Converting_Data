# TUTOS_NLP — Extracting, Exploring and Converting Data

Projet académique de NLP réalisé à partir du portail officiel Open Data du Maroc.

## Source de données
- Portail : https://data.gov.ma/
- Jeu de données : [Liste des établissements scolaires publics](https://data.gov.ma/data/fr/dataset/listes-des-etablissements-scolaires-publics)
- Producteur : Ministère de l'Éducation Nationale, du Préscolaire et des Sports (MENPS).
- Licence indiquée sur le portail : Open Data Commons Open Database License (ODbL).
- API CKAN : https://data.gov.ma/data/api/3/action/

## Structure
```text
TUTOS_NLP/
├── README.md
├── requirements.txt
├── data/
├── 01_data_extraction.ipynb
├── 02_data_exploring.ipynb
└── 03_converting_features.ipynb
```

## Ordre d'exécution
1. Ouvrir le projet dans Jupyter Notebook ou VS Code.
2. Installer les dépendances : `pip install -r requirements.txt`
3. Exécuter `01_data_extraction.ipynb`.
4. Exécuter `02_data_exploring.ipynb`.
5. Exécuter `03_converting_features.ipynb`.

Le premier notebook télécharge la ressource depuis le portail via l'API CKAN. Une connexion Internet est donc nécessaire lors de sa première exécution.

## Contenu pédagogique
- Tutorial 1 : API, PDF, Word, JSON, HTML, Regex, manipulation de chaînes et scraping responsable.
- Tutorial 2 : minuscules, ponctuation, stop words, standardisation, correction orthographique (démonstration anglaise), tokenisation, stemming, lemmatisation, EDA et pipeline.
- Tutorial 3 : One-Hot, Count Vectorizer, N-Grams, co-occurrence, Hashing, TF-IDF, Word2Vec et FastText.

## Notes
- Les méthodes linguistiques doivent être adaptées à la langue réelle des champs (français/arabe).
- La correction orthographique TextBlob est illustrée sur une phrase anglaise et n'est pas appliquée aux noms propres du jeu de données.
- Les modèles Word2Vec/FastText sont exploratoires : un corpus plus volumineux améliore leur qualité.
