# 🛡️ Identification de Primitives IdO pour la Détection d'Intrusion basée sur le Machine Learning

> Recherche appliquée : identifier les caractéristiques pertinentes dans l'IdO pour détecter les intrusions avec des modèles de Machine Learning.

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![SHAP](https://img.shields.io/badge/Explicabilité-SHAP-important?style=flat-square)

---

## 🎯 Objectif de recherche

**« Identification de primitives dans l'IdO pour la détection d'intrusion basée sur l'apprentissage machine »**

L'objectif : déterminer **quelles caractéristiques (primitives) sont pertinentes** pour la détection d'intrusions dans les réseaux IoT, en croisant plusieurs niveaux d'analyse.

## 🔬 Approche méthodologique (hybride)

| Approche | Description |
|---|---|
| **Top-down (théorique)** | Analyse théorique des protocoles et couches pour identifier les caractéristiques candidates |
| **Bottom-up (empirique)** | Analyse empirique des datasets réels pour valider l'importance des caractéristiques |
| **Machine Learning** | Entraînement et évaluation de modèles de classification |
| **Explicabilité** | Interprétation des décisions des modèles (SHAP, permutation importance) |

## 📡 Niveaux d'analyse des caractéristiques

1. **Physique / Liaison**
2. **Réseau**
3. **Transport**
4. **Application**
5. **Comportement / Système**

## 🗃️ Datasets étudiés

| Dataset | Domaine | Statut |
|---|---|---|
| KDDCup99 | Réseau classique | ✅ |
| NSL-KDD | Réseau classique (corrigé) | ✅ |
| UNSW-NB15 | Réseau moderne | ✅ |
| CIC-IDS2017 | Trafic réel | ✅ |
| BoT-IoT | IoT (botnets) | ✅ |
| ToN-IoT | IoT/Industriel | ✅ |
| IoT-23 | IoT (malware réel) | ✅ |
| CICIoT2023 | IoT | ✅ |
| Edge-IIoTset | IoT industriel/Edge | ✅ |

## 🛠️ Stack technique

- **Sélection de caractéristiques** : RFE, SFS, Information Gain, mRMR, Lasso, SHAP, permutation importance
- **Modèles** : Random Forest, MLP / réseaux de neurones, modèles supervisés
- **Frameworks** : scikit-learn, TensorFlow, Pandas, NumPy

## 📁 Structure du projet

```
├── data/                # Datasets (téléchargement automatisé)
├── notebooks/
│   ├── 01-exploration/  # Analyse exploratoire par dataset
│   ├── 02-selection/    # Sélection de caractéristiques (RFE, SFS, mRMR…)
│   └── 03-evaluation/   # Entraînement et évaluation des modèles
├── src/
│   ├── features/        # Extraction et sélection de primitives
│   ├── models/          # Random Forest, MLP, etc.
│   └── explainability/  # SHAP, permutation importance
├── results/             # Métriques, figures, rapports
└── README.md
```

## 🚀 Installation

```bash
git clone https://github.com/alphonse32/iot-intrusion-detection.git
cd iot-intrusion-detection
pip install -r requirements.txt
```

## 📈 Résultats attendus

*(À compléter avec vos résultats réels)*

- 📊 Comparaison des méthodes de sélection de caractéristiques (RFE vs SFS vs mRMR vs SHAP…)
- 🎯 Performance des modèles (accuracy, F1, ROC-AUC) avant/après sélection
- 🔍 Top caractéristiques les plus discriminantes par niveau d'analyse

---

## 📬 Contact

**Alphonse Sanou** — [LinkedIn](https://www.linkedin.com/in/alphonse-sanou) · [GitHub](https://github.com/alphonse32)
