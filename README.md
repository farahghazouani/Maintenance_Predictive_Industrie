<div align="center">

# ⚙️ Maintenance prédictive industrielle

**Surveiller un parc de machines, comprendre les pannes et estimer le risque de défaillance.**

![Python](https://img.shields.io/badge/Python-3.11-4A1538) ![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-D6457F) ![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-8E2F63) ![Plotly](https://img.shields.io/badge/Plotly-graphiques-4A1538)

[🎬 Démo vidéo](https://drive.google.com/file/d/1amtT1v9udKdOewb46GbOGED99pqcIbti/view) · [🖼️ Captures](#️-captures-décran) · [🚀 Lancer](#-lancer-lapplication)

</div>

---

![Vue d’ensemble du parc](vue-ensemble.png)

## 💡 Le projet en bref

Une panne non prévue arrête la production. Cette application analyse les mesures des capteurs et estime la probabilité de défaillance d’une machine, pour intervenir avant l’arrêt.

Projet académique, 2025-2026.

## ✨ Fonctionnalités

| Page | Ce qu’elle montre |
|---|---|
| 🏠 Vue d’ensemble | Indicateurs du parc, répartition sain ou panne, taux par type de machine |
| 📊 Distribution | Comparaison des capteurs entre machines saines et en panne |
| 🔬 Analyse multivariée | Corrélations et zones de stress mécanique |
| ⚠️ Modes de défaillance | Analyse de chaque type de panne |
| 🤖 Diagnostic prédictif | Probabilité de défaillance et action recommandée |

L’accès se fait par connexion, avec trois rôles : administrateur, opérateur et analyste.

## 🖼️ Captures d’écran

**Corrélations**

![Corrélations](correlations.png)

**Modes de défaillance**

![Modes de défaillance](modes.png)

**Diagnostic prédictif**

![Diagnostic](diagnostic.png)

## 📊 Données et modèle

- **Données :** AI4I 2020, un jeu de données synthétique de maintenance prédictive.
- **Volume :** 10 000 observations, dont 339 pannes (3,39 %).
- **Modèle :** Random Forest (100 arbres).
- **Variables :** type de machine, température de l’air, température du procédé, vitesse de rotation, couple et usure de l’outil.

| Niveau de risque | Probabilité |
|---|---|
| 🚨 Élevé : arrêt préventif recommandé | 60 % et plus |
| ⚠️ Modéré : surveillance renforcée | de 30 à 60 % |
| ✅ Faible | moins de 30 % |

## 🚀 Lancer l’application

```bash
git clone https://github.com/farahghazouani/systeme-complexe.git
cd systeme-complexe
pip install -r requirements.txt
streamlit run app.py
```

Les comptes de démonstration sont définis dans `app.py` (dictionnaire `USERS`). Ils ne conviennent pas à un usage réel.

## 🔭 Pistes d’amélioration

- Publier les métriques du modèle sur un jeu de test (rappel, précision, F1)
- Sortir les mots de passe du code
- Brancher des données de capteurs en temps réel

---

**Auteure :** [Farah Ghazouani](https://github.com/farahghazouani)
