# 📊 Tableau de bord du Secrétaire Général

> Rapport Power BI multi-pages de pilotage d'un Secrétariat Général : courrier, réclamations des citoyens et projets de développement.

**Contexte :** Wilaya de Casablanca · **Données arrêtées au :** 31/12/2025

---

## 🖼️ Aperçu

### 1. Synthèse
![Synthèse](images/synthese.png)

### 2. Suivi du courrier
![Suivi du courrier](images/courrier.png)

### 3. Réclamations des citoyens
![Réclamations](images/reclamations.png)

### 4. Projets de développement
![Projets](images/projets.png)

---

## 🎯 Objectif du projet

Un Secrétariat Général doit pouvoir répondre rapidement à trois questions :

1. **Courrier** : combien de courriers sont en attente, et dans quels services ?
2. **Réclamations** : les demandes des citoyens sont-elles traitées dans les délais ?
3. **Projets** : où en sont les projets de développement, et lesquels sont en retard ?

Ce tableau de bord **centralise ces informations dans un seul rapport**, avec des seuils d'alerte et des visuels lisibles, afin de faciliter le suivi et la prise de décision.

---

## 📈 Indicateurs clés (page Synthèse)

| Indicateur | Valeur | Seuil / objectif | Statut |
|---|---|---|---|
| Courriers en instance | 344 (6,7 % des courriers entrants) | 300 | 🔴 Alerte |
| Délai de réponse au courrier | 11,3 jours | 10 jours | 🔴 Alerte |
| Réclamations traitées | 95,5 % (5 662 en 2025) | 95 % | 🟢 OK |
| Délai de traitement des réclamations | 12,1 jours | – | – |
| Taux d'engagement des projets | 78,6 % (1 775,6 sur 2 259,0 MDH) | – | – |
| Projets en retard | 26 sur 120 | 20 | 🔴 Alerte |

---

## 🔍 Principaux enseignements

**📬 Courrier**
- Le délai de réponse s'est amélioré en 2025 par rapport à 2024, mais reste au-dessus de l'objectif de 10 jours.
- Le service **DCT** concentre le plus grand nombre de courriers en instance (60).

**📣 Réclamations**
- Le portail **Chikaya** est le premier canal de dépôt (45,3 %).
- **Moulay Rachid** est la préfecture qui reçoit le plus de réclamations (894).
- La **voirie et l'éclairage public** arrivent en tête des catégories (1 003).

**🏗️ Projets**
- L'engagement varie fortement selon les secteurs : de **93,5 %** (Éducation) à **57,4 %** (Sport et jeunesse).
- **26 projets sont en retard**, représentant **571,4 MDH** de budget concerné.

---

## 🛠️ Outils et technologies

| Outil | Utilisation |
|---|---|
| **Power BI Desktop** | Conception du rapport et navigation entre les pages |
| **Power Query** | Import et consolidation de 12 fichiers mensuels, nettoyage des données |
| **DAX** | Mesures regroupées dans une table `_Mesures` (délais, taux, retards, couleurs dynamiques) |
| **Modélisation** | Tables de faits et de dimensions (services, préfectures, secteurs, mois) |

---

## ⚙️ Travail réalisé

- Consolidation et nettoyage des données sources
- Modélisation des données et création des mesures DAX
- Mise en forme conditionnelle : cartes KPI avec alertes selon des seuils (🔴 alerte / 🟢 OK)
- Titres de graphiques orientés message (ex. : « Le délai de réponse au courrier baisse en 2025 »)
- Navigation entre 4 pages : Synthèse, Courrier, Réclamations, Projets
- Filtres et segments pour explorer les données

---

## 💡 Compétences mises en œuvre

- Analyse et visualisation de données
- Modélisation de données et DAX
- Storytelling avec les données
- Conception d'un tableau de bord orienté décideur
- Compréhension d'un besoin métier (administration publique)

---

## 📁 Structure du dépôt

```
tableau-de-bord-secretaire-general/
├── README.md
└── images/
    ├── synthese.png
    ├── courrier.png
    ├── reclamations.png
    └── projets.png
```

---

> ⚠️ **Avertissement :** les données présentées sont fictives et ne reflètent pas des chiffres officiels.

---

## 👩‍💻 Auteure

**Amira Lemrani**
📍 Maroc · 🔗 [LinkedIn](https://www.linkedin.com/in/amira-lemrani-b3b45423b/) · 📧 lemraniamira@gmail.com

⭐ Si ce projet vous plaît, n'hésitez pas à laisser une étoile ou à me faire un retour !
