# Graphe de Similarité — Patients Diabétiques

Application interactive développée dans le cadre du projet Graphes et OpenData (Licence MIAGE — Université Paris Nanterre).

## Lancer l'application en local

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Structure du projet

```
├── app.py                          # Application Streamlit
├── requirements.txt                # Dépendances Python
└── data/
    ├── diabetes_data_cleaned.csv   # Données nettoyées (1 879 patients)
    └── diabetes_data_normalized.csv # Données normalisées (Z-score)
```

## Utilisation

Au lancement, l'application détecte automatiquement les fichiers CSV dans le dossier `data/`.
Si les fichiers ne sont pas trouvés, un formulaire de téléversement s'affiche.

## Auteurs

Kenza CHANAZ & Fatoumata DEMBELE — L3 MIAGE 2025-2026
