# 🔬 Analyse de lésions cutanées par vision par ordinateur (OpenCV)

Pipeline de **vision par ordinateur classique** (sans Deep Learning) qui détecte, segmente et analyse une lésion de la peau sur une image dermoscopique (ISIC 2017). Il extrait des **caractéristiques morphologiques et de texture**, puis calcule un **score de risque basé sur la règle ABCDE**.

📓 **Notebook :** [`skin_lesion_opencv.ipynb`](skin_lesion_opencv.ipynb)

---

## 🔧 Pipeline

```
Image dermoscopique (ISIC 2017)
   │
   ▼  Prétraitement      → redimensionnement 512×512, niveaux de gris, histogrammes
   ▼  Filtres            → comparaison Gaussien / Médian / Bilatéral / CLAHE
   ▼  Segmentation       → comparaison Otsu / Adaptatif / Triangle / Watershed (retenu : Triangle)
   ▼  Morphologie        → fermeture (noyau elliptique), conservation et remplissage de la plus grande région
   ▼  Contours           → Canny, Sobel, Laplacien, plus grand contour (findContours)
   ▼  Morphologie        → aire, périmètre, circularité, irrégularité, diamètre
   ▼  Texture            → GLCM (contraste, homogénéité, énergie, corrélation), entropie LBP, coins de Harris, blobs
   ▼  Score ABCDE        → lésion « suspecte » ou « peu suspecte »
```

## 📏 Score de risque basé sur la règle ABCDE

| Critère | Mesure | Suspect si |
|---|---|---|
| **A** – Asymétrie | Non-recouvrement du masque avec son reflet selon ses 2 axes principaux | > 0,20 |
| **B** – Bords | Circularité $4\pi A / P^2$ ou irrégularité $P / \sqrt{A}$ | < 0,5 ou > 20 |
| **C** – Couleurs | Nombre de couleurs dermoscopiques (blanc, rouge, brun clair, brun foncé, bleu-gris, noir) | ≥ 3 |
| **D** – Diamètre | Plus grand côté du rectangle englobant | > 200 px |
| **E** – Évolution | Comparaison de 2 examens de la même lésion (après normalisation de l'éclairage) | aire ou diamètre +20 %, nouvelle couleur, asymétrie +0,05 |

Score ABCD sur 4 pour une image seule, **ABCDE sur 5** avec deux examens : lésion **suspecte à partir de 2 critères**.

## 📊 Résultats (12 images ISIC 2017)

- **5 lésions jugées suspectes**, 7 peu suspectes.
- Exemple `ISIC_0000009` : 3 couleurs (brun clair, brun foncé, bleu-gris) et diamètre de 313 px → **score 2/4, suspecte**.
- Exemple `ISIC_0014821` : 2 couleurs et circularité de 0,71 → **score 1/4, peu suspecte**.

**Critère E, testé sur un suivi simulé** à partir de `ISIC_0000012` (ISIC 2017 ne contient pas de suivi réel) :

| Second examen | Changements détectés | E | Score ABCDE |
|---|---|---|---|
| Lésion qui grossit et fonce | aire +70 %, diamètre +29 %, nouvelle couleur (noir) | 1 | **3/5, suspecte** |
| Lésion stable (lumière +5 %, rotation 5°) | aucun | 0 | **0/5, peu suspecte** |

Le cas stable a révélé que la détection des couleurs était sensible à l'éclairage : une **normalisation sur la peau saine** a été ajoutée pour éviter cette fausse alerte.

---

## ⚠️ Limites et pistes d'amélioration

- Sur ces images, **A** ne se déclenche jamais et **D** presque toujours : les seuils, fixés à la main, doivent être **calibrés** sur des images annotées.
- Le diamètre est mesuré en **pixels**, sans échelle physique (la règle clinique utilise 6 mm).
- **E (Évolution)** n'est validé que sur un suivi **simulé** : il faudrait de vraies photos d'un même patient à plusieurs dates.
- La segmentation n'est pas encore évaluée sur les masques de référence ISIC (Dice, IoU), ni le score sur les diagnostics réels.
- Pistes : apprendre les seuils à partir des caractéristiques ABCD et de texture, puis comparer avec un U-Net.
- Projet d'apprentissage : il **ne remplace pas un diagnostic médical**.

---

## 🛠️ Technologies

Python · OpenCV · scikit-image (GLCM, LBP) · NumPy · pandas · Matplotlib

## ▶️ Reproduire

1. Télécharger les images du jeu de données [ISIC 2017](https://challenge.isic-archive.com/data/#2017) et les placer dans `data/ISIC-2017_Training_Data/` (et `ISIC_0014821.jpg` dans `data/`).
2. `pip install -r requirements.txt`
3. Exécuter le notebook.

---

👩‍💻 **Karima Chiha** — Élève ingénieure en Génie Informatique, spécialité IA & Data Science · [LinkedIn](https://linkedin.com/in/karima-chiha-815b43412)
