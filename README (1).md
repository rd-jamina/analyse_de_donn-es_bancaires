# 🏦 Détection de fraude bancaire — Analyse & Machine Learning

Projet d'analyse de données et de machine learning visant à détecter les transactions bancaires frauduleuses à partir de données réelles (anonymisées) issues de Kaggle.

## 📌 Objectif du projet

Identifier automatiquement les transactions frauduleuses parmi un très grand volume de transactions légitimes, à l'aide d'une analyse exploratoire approfondie et de modèles de classification supervisée.

**KPI de succès :** Recall élevé (minimiser les fraudes non détectées), Precision correcte, F1-score, AUC-PR.

## 📊 Dataset

- **Source :** [Credit Card Fraud Detection — Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Contenu :** 284 807 transactions bancaires européennes réalisées en septembre 2013
- **Colonnes :**
  - `Time` : secondes écoulées depuis la première transaction du dataset
  - `V1` à `V28` : composantes issues d'une PCA (anonymisation des variables originales, confidentielles)
  - `Amount` : montant de la transaction
  - `Class` : variable cible (0 = transaction normale, 1 = fraude)
- **Déséquilibre des classes :** seulement ~0,17 % de fraudes (492 fraudes sur 284 807 transactions)

⚠️ Le fichier `creditcard.csv` étant trop volumineux (~150 Mo) pour être hébergé directement sur GitHub, il est fourni **compressé en `.zip`** dans le dossier `data/`. Voir la section [Installation](#-installation--utilisation) pour la décompression.

## 🗂️ Structure du projet

```
detection-fraude-bancaire/
│
├── data/
│   └── creditcard.zip          # dataset compressé (à décompresser)
│
├── notebooks/
│   └── detection_fraude_bancaire.ipynb   # notebook principal d'analyse
│
├── outputs/
│   ├── figures/                 # graphiques exportés
│   └── models/                  # modèles entraînés sauvegardés (optionnel)
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 🧭 Étapes du projet

1. **Définition du problème et des objectifs**
2. **Recherche et sélection du dataset**
3. **Chargement des données**
4. **Nettoyage des données** (valeurs manquantes, doublons)
5. **Analyse des données** (colonnes dominantes, corrélations)
6. **Analyse exploratoire (EDA)** (distributions, déséquilibre des classes)
7. **Data mining** (PCA, clustering)
8. **Feature engineering** (standardisation, SMOTE)
9. **Feature selection** (ANOVA, Random Forest, RFE)
10. **Modélisation** (Logistic Regression, Random Forest, XGBoost, Isolation Forest)
11. **Évaluation** (matrice de confusion, courbe Precision-Recall, AUC-ROC)
12. **Interprétation des résultats** et recommandations

## ⚙️ Installation & utilisation

### 1. Cloner le dépôt
```bash
git clone https://github.com/<ton-utilisateur>/detection-fraude-bancaire.git
cd detection-fraude-bancaire
```

### 2. Décompresser le dataset
```bash
cd data
unzip creditcard.zip
cd ..
```

### 3. Créer un environnement virtuel (recommandé)
```bash
python -m venv venv
source venv/bin/activate      # Linux / macOS
venv\Scripts\activate         # Windows
```

### 4. Installer les dépendances
```bash
pip install -r requirements.txt
```

### 5. Lancer Jupyter Lab
```bash
jupyter lab
```
Ouvrir ensuite `notebooks/detection_fraude_bancaire.ipynb` et exécuter les cellules dans l'ordre.

## 📦 Dépendances principales

- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- imbalanced-learn (SMOTE)
- xgboost

Voir le détail dans [`requirements.txt`](requirements.txt).

## 📈 Résultats clés

| Modèle | Precision | Recall | F1-score | AUC |
|---|---|---|---|---|
| Logistic Regression | *à compléter* | *à compléter* | *à compléter* | *à compléter* |
| Random Forest | *à compléter* | *à compléter* | *à compléter* | *à compléter* |
| XGBoost | *à compléter* | *à compléter* | *à compléter* | *à compléter* |

*(Tableau à mettre à jour avec les résultats obtenus après exécution du notebook)*

**Variables les plus discriminantes pour la fraude :** `V14`, `V17`, `V12`, `V10` (à confirmer après exécution).

## 🔍 Limites connues

- Les variables `V1`–`V28` sont anonymisées (issues d'une PCA) : pas d'interprétation métier directe possible
- Dataset limité à 2 jours de transactions : pas de saisonnalité longue durée observable
- Fort déséquilibre des classes nécessitant des précautions méthodologiques (SMOTE, métriques adaptées)

## 📄 Licence

Dataset sous licence [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/) — voir la page Kaggle du dataset pour les détails d'attribution (ULB Machine Learning Group).

## 👤 Auteur

*(Ton nom / pseudo GitHub)*
