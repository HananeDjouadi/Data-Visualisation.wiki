# Cahier d'avancement

Ce cahier retrace les étapes du projet, ce qui a été produit à chaque étape et les décisions prises.

---

## Étape 1 — Questions et vote

- Chaque membre a proposé des questions de la forme « Comment pourrait-on aider [public] à [tâche] ? ». Nous en avons retenu 10.
- **Vote :** Q5 = 3, Q6 = 3, Q7 = 2, Q1 = 1.
- **Décision :** fusionner les questions 5 (scénarios France 2035), 6 (data centers et électrification du port de Marseille) et 7 (eau en période de sécheresse) en une seule question, en gardant la question 1 (croissance du calcul des modèles d'IA) pour l'introduction.

> Comment pourrait-on aider les décideurs et les habitants à comprendre comment la croissance des data centers pèse sur l'électricité et l'eau, de la France jusqu'à un territoire comme Marseille ?

## Étape 2 — Brainstorming : 10 idées

- 10 esquisses papier, chacune avec : ce qu'elle montre, comment la lire, pourquoi elle répond à la question, données.
- Idées 2 et 3 → tâche T1 (scénarios, désaccord des sources) ; idée 6 → T2 (carte de France) ; idées 7 à 10 → T3 (Marseille) ; idées 1, 4 et 5 → introduction et contexte.
- Esquisses : voir [Document de cadrage, partie 7](Document-de-cadrage#7-esquisses-initiales).

## Étape 3 — Crazy 8s

- 3 × 8 variantes autour de la carte de France : points par statut, bulles, régions colorées, carte en carrés, hexagones, densité, encarts Île-de-France / Marseille, fiche au clic, filtres, récit en étapes.
- **Décision :** des points par statut (gris = existant, bleu = projet, triangle rouge = opposition), complétés par des barres par région, des compteurs et une fiche au clic. La taille des points ne représente pas les MW, car la puissance par site n'est pas disponible.

## Étape 4 — Maquettes et document de cadrage

- 3 maquettes numériques, une par tâche : A (scénarios et désaccord des sources), B (carte de France), C (port de Marseille : jauge de capacité, MW, eau).
- Rédaction du [document de cadrage](Document-de-cadrage) : problème, public, tâches, sources, travaux connexes, organisation, esquisses.
- **13/12/2026 :** publication du document de cadrage sur le wiki.

## Étape 5 — Corrections après relecture interne

- Retrait de la valeur « 1 ferry = 2,5 MW », qui n'avait pas de source (maquette C et texte).
- Les valeurs inventées de la jauge (data centers 45 MW, ferries 15 MW) sont marquées d'un astérisque et signalées comme illustratives.
- Ajout de la question 10, absente du scan de l'étape 1 (écrite à la main sous la question 9).
- Ajout d'une remarque sous l'idée 6 : la taille des points ne représentera pas les MW.
- README du dépôt complété (sujet, membres, liens vers le wiki).

---

## Étape 6 — Peer-review

- **18/12/2026 :** relecture du document de cadrage du groupe 11 selon le canevas du cours.
- Résultat : [Peer-review : Groupe 2 sur Groupe 11](Peer-review-Groupe2-sur-Groupe11).

## Étape 7 — Données

- **18/12/2026 (Leticia) :**
  - nettoyage de l'export daté de la carte uMap : sites, régions, puissances ;
  - données de la maquette A : consommation des data centers (SDES, Arcep) et scénarios 2030-2035, au format `source, annee, TWh, type` ;
  - fusion des sites uMap avec la consommation électrique régionale (RTE 2024) ;
  - eau estimée des data centers de Marseille, à partir de Data Center Bombs (`eau_marseille.csv`).
- **19/12/2026 (Hanane) :** oppositions et recours visant les projets (`oppositions_projets.csv`), arrivées des câbles sous-marins et pays reliés (`atterrissements.csv`, `cables_pays.csv`).
- **19/12/2026 (Aldjia) :** chiffres du port de Marseille sourcés un par un (`port_marseille.csv`) : capacité du port, paquebots, poste des quais, bus électriques de la RTM, pollution des navires, demandes de raccordement au nord de Marseille.
- **Règle suivie :** chaque chiffre a sa source (document, année, lien) dans le CSV. Les fichiers remplis à la main sont listés dans le README.

## Étape 8 — Prototypes D3 et page d'accueil

- **Maquette A (Leticia, 18-19/12) :** estimations 2024 et scénarios 2035, clic sur une source, boutons par organisme, animations, section sur les périmètres.
- **Maquette B (Hanane, 18/12) :** carte de France des sites existants, projets et oppositions, avec filtres, compteurs, barres par région et zoom.
- **Page d'accueil (Hanane, 18/12) :** la question, puis les trois échelles (la France, les régions, le port de Marseille).
- **Maquette C (Aldjia, 19/12) :** suit la maquette du cadrage : plan du port, jauge de capacité, barres « un data center face aux bateaux », eau en piscines olympiques.
- **Décisions pour la maquette C :**
  - les valeurs inventées de la maquette sont remplacées par des valeurs sourcées : capacité du port de 13 MW avant l'électrification des quais et 108 MW aujourd'hui, au lieu de 68 → 108 → 150 MW ; paquebot de 16 MW ;
  - les ferries sont retirés de la jauge, faute de source ; à la place, une option « Tous les navires (2029) » ajoute les 70 MW prévus par le port ;
  - la phrase « Tout passe par la même capacité de raccordement » est corrigée : les data centers et les quais sont sur le même réseau électrique local, mais chacun a son propre poste. Une note sous la jauge le précise ;
  - une seule source pour la puissance des data centers (Data Center Bombs), la même que pour l'eau.

## Étape 9 — Retours du prof

Nous avons présenté au prof ce que nous voulions faire. Il était d'accord et nous a proposé des ajouts.

| Ce que le prof a proposé | Maquette | Ce que nous avons fait |
|---|---|---|
| Montrer ce qu'un data center **empêche**, pas seulement ce qu'il consomme : combien de paquebots ne peuvent pas être branchés, combien de bus électriques (« analyse territoriale ») | C | Ouverture : MRS5 = 1,4 paquebot = 440 bus en recharge. Nouveau bloc « Ce que ça empêche : les bus électriques », avec un menu pour choisir le data center |
| Utiliser des **équivalences** avec des unités cohérentes (puissance, ou énergie par jour ou par an) | C | Toutes les comparaisons sont en MW. L'énergie (GWh par an, MWh par jour) est donnée à part, sans être mélangée aux MW |
| Retrouver dans la presse les chiffres sur la **pollution des paquebots à quai** et sur l'**électrification des bus** de la métropole | C | Bloc « Pourquoi brancher les paquebots ? » : −28 % d'oxydes d'azote grâce à l'électrification des quais (AtmoSud), Carnival 10 fois plus d'oxyde de soufre que les voitures d'Europe (Transport & Environment). Bus : 89 bus électriques à la RTM début 2026 |
| Regarder l'**impact sur les populations locales** | C | Les habitants des quartiers Nord, exposés aux fumées du port, et les deux points de vue sur la concurrence entre data centers et quais (habitants / Digital Realty) |
| Les data centers se placent près des villes et des **backbones** (câbles sous-marins) | B | Couche des arrivées de câbles sous-marins sur la carte, avec les pays reliés |
| Dans les vues globales, on ne sait pas tout de suite quoi regarder | A | Les TWh sont exprimés en % de la consommation électrique française, avec des repères régionaux (Bretagne, Île-de-France) |

- **Précaution ajoutée :** une équivalence de puissance n'est pas une cause. La page dit « la même puissance que… » et jamais « MRS5 empêche… », car aucune source ne le prouve.

## Étape 10 — Conclusion et README

- **19/12/2026 (Hanane) :** page de conclusion « Alors, le réseau suit-il ? » (2035, demain, aujourd'hui, trois questions à poser sur un projet près de chez soi, méthode et limites). Les trois maquettes y mènent.
- **19/12/2026 (Hanane, Leticia) :** README mis à jour : les quatre pages, les interactions de chaque maquette, les fichiers de données et leurs sources, le lancement en local, le rôle de chacune.

## Prochaines étapes
| Étape | Contenu | Qui | Échéance |
|---|---|---|---|
| Wiki | Cahier d'avancement, document de cadrage (maquette C corrigée), lien vers le site sur l'accueil du wiki | Aldjia | avant le 06/01/2027 |
| Relecture du site | Tester toutes les pages en ligne (GitHub Pages), vérifier les liens et les sources | Tout le groupe | avant le 06/01/2027 |
| Soutenance | Présenter le parcours France → régions → Marseille → conclusion, et ce que nous avons changé après les retours du prof | Tout le groupe | 06/01/2027 |
