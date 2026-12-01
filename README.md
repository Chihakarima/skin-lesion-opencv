# 🔬 Analyse de lésions cutanées par vision par ordinateur (OpenCV)

Pipeline de **vision par ordinateur classique** (sans Deep Learning) qui détecte, segmente et analyse une lésion de la peau sur une image dermoscopique, puis calcule un **score de risque inspiré de la règle ABCDE**.

📓 **Notebook :** [`skin_lesion_opencv.ipynb`](skin_lesion_opencv.ipynb)

---

## 🔧 Pipeline

```
Image dermoscopique (ISIC 2017)
   │
   ▼  Prétraitement      → redimensionnement 512×512, niveaux de gris, histogrammes
   ▼  Filtres            → comparaison Gaussien / Médian / Bilatéral / CLAHE  (retenu : Bilatéral + CLAHE)
   ▼  Segmentation       → comparaison Otsu / Adaptatif / Triangle / Watershed (retenu : Triangle)
   ▼  Morphologie        → fermeture (noyau elliptique), conservation et remplissage de la plus grande région
   ▼  Contours           → Canny, Sobel, Laplacien, plus grand contour (findContours)
   ▼  Mesures            → aire, périmètre, circularité, irrégularité, diamètre
   ▼  Texture            → coins de Harris, détection de blobs
   ▼  Score de risque    → lésion « suspecte » ou « peu suspecte »
```

## 📏 Score de risque

| Critère ABCDE | Mesure | Seuil |
|---|---|---|
| **B** – Bords | Circularité $4\pi A / P^2$ | < 0,5 |
| **B** – Bords | Irrégularité $P / \sqrt{A}$ | > 20 |
| **D** – Diamètre | Plus grand côté du rectangle englobant | > 200 px |
| Texture | Nombre de coins de Harris | > 800 |
| Texture | Nombre de blobs | > 5 |

Score sur 5 : une lésion est jugée **suspecte à partir de 3 points**.

**Exemples :**
- `ISIC_0000009` : circularité 0,45, diamètre 317 px → ⚠️ **suspecte**
- `ISIC_0014821` : circularité 0,71, diamètre 298 px → ✅ **peu suspecte** (score 1/5)

---

## ⚠️ Limites et pistes d'amélioration

- Seuls les critères **B** et **D** de la règle ABCDE sont implémentés : l'**asymétrie** (A) et la **couleur** (C) restent à ajouter.
- Le diamètre est mesuré en **pixels**, sans échelle physique (la règle clinique utilise 6 mm).
- Les seuils sont **fixés à la main** et la segmentation n'est **pas encore évaluée** sur les masques de référence ISIC (Dice, IoU).
- Piste : comparer avec une segmentation par Deep Learning (U-Net).
- Projet d'apprentissage : il **ne remplace pas un diagnostic médical**.

---

## 🛠️ Technologies

Python · OpenCV · NumPy · Matplotlib — exécuté sur **Google Colab**.

## ▶️ Reproduire

1. Télécharger les images du jeu de données [ISIC 2017](https://challenge.isic-archive.com/data/#2017).
2. `pip install -r requirements.txt`
3. Ouvrir le notebook et adapter la variable `path` vers vos images.

---

👩‍💻 **Karima Chiha** — Élève ingénieure en Génie Informatique, spécialité IA & Data Science · [LinkedIn](https://linkedin.com/in/karima-chiha-815b43412)
