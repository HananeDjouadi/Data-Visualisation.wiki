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

## Prochaines étapes

| Étape | Contenu | Échéance |
|---|---|---|
| Peer-review | Relire le document de cadrage d'un autre groupe selon le canevas, mettre le lien dans le tableur | semaine du 15/12/2026 |
| Données | Export daté de la carte uMap, CSV des estimations et scénarios (`source, annee, TWh, type`), valeurs du port de Marseille sourcées une par une | |
| Prototype | Première version D3 des maquettes A, B et C | |
| Mise en ligne | Activer GitHub Pages dès qu'il y a du code | |
