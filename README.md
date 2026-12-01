# 🕵️ Le mystère des clients disparus — Analyse de données avec Python

> **Cas d'étude pédagogique** réalisé dans le cadre de la formation *Python pour l'analyse des données* (sup2tech).
> MarchéPlus est une enseigne **fictive** et les données sont **simulées**.

clients-disparus-analyse/images/Question personnelle.png

## 🎯 Le problème

Depuis l'été, le magasin de Rabat de la chaîne MarchéPlus perd des clients, alors que les autres magasins vont bien.
Le directeur commercial voulait savoir : **est-ce vrai, pourquoi, combien ça coûte et que faire ?**

## 🗂️ Les données

| Fichier | Contenu | Taille |
|---|---|---|
| `tickets.csv` | Passages en caisse (janvier → octobre 2026) | 33529 lignes |
| `clients.csv` | Clients de la carte fidélité | 1762 lignes |
| `magasins.csv` | Les 5 magasins | 5 lignes |
| `attente_caisse.csv` | Temps d'attente moyen en caisse, par jour et par magasin | 1520 lignes |

## 🧹 Qualité des données

| Problème trouvé | Lignes | Décision | Pourquoi |
|---|---|---|---|
| Doublons stricts et doublons sur ticket_id | 150 | Supprimés (.drop_duplicates()) | Éviter de compter deux fois les mêmes tickets |
| Casse non standard sur magasin (rabat, RABAT, MARRAKECH, tanger) | 519 | Standardisées (.str.strip().str.title()) | Regrouper correctement chaque magasin sans scinder les catégories |
| Formats de dates non standard (YYYY/MM/DD au lieu de YYYY-MM-DD) | 1 008 | Normalisées (pd.to_datetime) | Assurer un tri chronologique et une découpe temporelle homogènes |
| Valeurs négatives sur montant (min = -885.00) et nb_articles (min = -1) | 60 | Filtrées ou traitées selon règle métier (ex. retours/avoirs ou anomalies) | Éviter de fausser le CA, le panier moyen et le nombre d'articles |
| Valeurs manquantes sur client_id | 9 820 | Conservées pour le CA/tickets, exclues des analyses par client | Les passages hors carte fidélité restent valides pour le CA global, mais pas pour le suivi client/rétention |

## 🔍 Démarche

1. **Contrôle qualité et nettoyage** des 4 fichiers (tickets.csv, clients.csv, magasins.csv, attente_caisse.csv)

2. **Constat** : À partir de juillet 2026, le magasin de Rabat enregistre un décrochage net de sa fréquentation et de son chiffre d'affaires sur juillet–octobre, contrastant avec la dynamique du reste du réseau.

3. **Cause** : La chute d'activité est liée à une dégradation opérationnelle en caisse : le temps d'attente moyen à Rabat passe d'environ 4,4 min avant juillet à 12,9 min à partir de juillet (+8,4 min), avec une corrélation négative marquée entre l'attente et le volume de tickets.

4. Segmentation de la clientèle fidèle et analyse des taux de rétention par segment : la comparaison des segments Piliers, Réguliers et Occasionnels sur la période septembre–octobre met en évidence une baisse critique de la rétention des Piliers à Rabat, où le taux atteint 43,9 %, contre 100,0 % dans les autres magasins, soit un écart de −56,1 points de pourcentage.

5. Analyse par jour de la semaine : Mise en évidence d’une concentration des tensions les vendredis et samedis, avec des temps d’attente moyens à Rabat atteignant respectivement environ 15,6 et 15,3 minutes dès juillet, ainsi que des baisses de fréquentation les plus marquées sur ces mêmes créneaux.

6. Coût du problème et simulation de scénarios : valorisation de la marge perdue à 21 % (99 508,97 DH sur juillet–octobre, soit environ 24 877,24 DH/mois) comparée aux économies RH/opérations, et modélisation de l'ouverture de caisses par régression linéaire avec NumPy (np.polyfit).

## 📊 Résultats clés

- Le CA réalisé par Rabat de juillet–octobre atteint 700 409,92 DH, contre 1 174 262,16 DH prévus d’après la trajectoire des autres magasins (-26,21 % vs janvier–juin), ce qui représente 473 852,24 DH de CA perdu sur la période.

- Le CA réalisé par Rabat de juillet–octobre atteint 700 409,92 DH, contre 1 174 262,16 DH prévus d’après la trajectoire des autres magasins (-26,21 % vs janvier–juin), ce qui représente 473 852,24 DH de CA perdu sur la période.

- La rétention en septembre–octobre est nettement plus faible à Rabat que dans les autres magasins : seuls 43,9 % des Piliers y reviennent, contre 100,0 % ailleurs (-56,1 pts), 70,1 % des Réguliers (contre 94,6 %, -24,6 pts) et 60,0 % des Occasionnels (contre 77,5 %, -17,5 pts).

 Le vendredi et le samedi sont les plus affectés, l’attente moyenne atteignant ~15,6 min et ~15,3 min dès juillet (contre ~5,1–5,2 min auparavant)

- Coût estimatif : 99 508,97 DH de marge perdue (21 % du CA perdu) entre juillet et octobre (soit environ 24 877,24 DH par mois pendant 4 mois), à mettre en regard des économies RH/opérations.

## 💡 Recommandations

1. Renforcer en priorité l’ouverture des caisses le vendredi et le samedi, lorsque les pics d’attente atteignent respectivement environ 15,6 et 15,3 minutes. Calibrer le renfort de 1 à 3 caisses, selon la simulation de la Mission 7.2, sur les créneaux de forte affluence plutôt que de le maintenir en continu toute la semaine. L’objectif est de maximiser le gain net mensuel : marge récupérée au taux de 21 %, estimée à partir de la pente calculée avec np.polyfit et du panier moyen depuis juillet, après déduction du coût mensuel des caisses supplémentaires.

2. Mettre en place un pilotage quotidien de l’attente à Rabat, assorti d’un seuil d’alerte, par exemple au-delà de 8 minutes, et maintenir une surveillance à Casablanca. Suivre l’attente moyenne par jour et par créneau afin de déclencher l’ouverture de caisses avant la saturation. À Casablanca, surveiller particulièrement les pics du week-end, proches de 7,8 minutes, pour éviter une dérive similaire à celle observée à Rabat.

3. Déployer une action ciblée de reconquête auprès des clients Piliers de Rabat, dont la rétention est tombée à 43,9 %, contre 100,0 % ailleurs. Associer une amélioration rapide du passage en caisse à un suivi relationnel ou à un geste de fidélité destiné aux clients réguliers et Piliers inactifs depuis juillet, afin de limiter les effets durables de cette désaffection, à l’origine de 99 508,97 DH de marge perdue.

## 🙋 Ma question personnelle

Casablanca a aussi un fort volume de clients. Risque-t-il de connaître le même décrochage que Rabat, ou sa tension est-elle déjà proche d'un point de bascule le week-end ?

![Question personnelle](images/Question_personnelle.png)

## 🛠️ Outils

Python · **NumPy** · **pandas** · **Matplotlib** · **Seaborn** · Google Colab

## 📁 Structure du dépôt

```
├── README.md
├── Projet_Final_Notebook_KERS ISMAIL.ipynb.ipynb
├── data/
│   ├── tickets.csv
│   ├── clients.csv
│   ├── magasins.csv
│   └── attente_caisse.csv
└── images/
    ├── tableau_de_bord.png
    └── Question_personnelle.png
```

## ▶️ Reproduire l'analyse

1. Cloner le dépôt ou ouvrir le notebook dans Google Colab
2. Installer les bibliothèques : `pip install numpy pandas matplotlib seaborn`
3. Exécuter le notebook de haut en bas

## 📚 Ce que j'ai appris

- La vérification des données et le croisement des sources constituent des préalables indispensables à toute conclusion. L’analyse conjointe du temps d’attente en caisse, du nombre de tickets, du chiffre d’affaires et de la rétention par segment permet de distinguer un véritable goulot d’étranglement opérationnel d’un effet de saisonnalité ou d’une tendance à l’échelle du réseau.

- La délimitation du périmètre d’analyse et de la période étudiée permet d’identifier les interventions les plus rentables. Comparer la situation de Rabat à la dynamique des autres magasins (−26,21 % sur la période de juillet à octobre), puis examiner les écarts selon le jour de la semaine et le segment de clientèle, évite d’appliquer des mesures uniformes à l’ensemble de la semaine ou du réseau.

- Une corrélation ou une variation agrégée ne suffit toutefois pas à établir un diagnostic. Celui-ci doit reposer sur la convergence de plusieurs indicateurs. À Rabat, l’augmentation du temps d’attente (+8,4 minutes en moyenne, avec des niveaux atteignant environ 15,6 minutes le vendredi et 15,3 minutes le samedi), la faible rétention du segment des Piliers (43,9 %, contre 100,0 % dans les autres magasins) et le manque à gagner de 473 852,24 DH de chiffre d’affaires, correspondant à 99 508,97 DH de marge perdue au taux de 21 %, convergent vers un même diagnostic.

## 📬 Contact

Ismail KERS — https://www.linkedin.com/in/ismail-kers-7b31523b5/ — ismail.kers@uir.ac.ma
