# Peer-review projet Dataviz Lyon1 M2 2026-2027

**Date :** 18/12/2026
**Groupe auteur de la relecture :** groupe 2 (Leticia Ghilas, Hanane Djouadi, Aldjia Yennek)
**Groupe sur lequel porte la relecture :** groupe 11 (Siyaman Mohamed, Doaa Samadi, Nina Allam)

## Problème

> *Reformuler le problème tel que vous l'avez compris (2/3 phrases maximum).*

Pour une même tâche, deux modèles d'IA peuvent consommer des quantités d'énergie très différentes. Le projet veut aider des étudiants en informatique et des développeurs à comparer ces consommations et à comprendre d'où vient l'écart : taille du modèle, architecture ou matériel utilisé.

> *Clarifier si le problème vous semble valide. Si oui proposer une direction en particulier qui vous semble intéressante à creuser, si non proposer une alternative réaliste (même données / même contexte global).*

Oui, le problème nous semble valide : la question est précise, le public est cohérent et les données existent.

La direction à creuser est le « pourquoi » de votre question. Pour l'instant, la maquette montre surtout **combien** chaque modèle consomme. Vous pourriez laisser l'utilisateur choisir deux modèles, puis décomposer leur écart : longueur des réponses, paramètres actifs, GPU, nombre de requêtes traitées en parallèle. Toutes ces informations sont déjà dans votre fichier de données.

## État de l'art

> *Proposer deux références (projet, site, article scientifique) complétant celles citées, soyez précis et expliquer pourquoi elle vous semble intéressante pour le groupe*

1. **Article scientifique :** A. S. Luccioni, Y. Jernite, E. Strubell, *Power Hungry Processing: Watts Driving the Cost of AI Deployment?*, ACM FAccT 2024 ([arxiv.org/abs/2311.16863](https://arxiv.org/abs/2311.16863)).
   L'étude mesure l'énergie de 88 modèles sur 10 tâches. Elle montre qu'un modèle génératif généraliste consomme beaucoup plus qu'un modèle spécialisé, même à nombre de paramètres comparable. C'est intéressant pour vous, car la taille seule n'explique donc pas les écarts.

2. **Projet de visualisation :** *AIBalance*, hackathon ADEME 2026 ([data.gouv.fr/reuses/aibalance](https://www.data.gouv.fr/reuses/aibalance)).
   Ce projet croise trois jeux de données de la plateforme publique Compar:IA pour analyser 109 modèles sur 18 catégories de tâches, et met en regard l'énergie et la qualité des réponses. C'est une piste pour l'axe « performance » de votre esquisse du nuage de points, remplacé par le débit dans la maquette.

## Proposition

> *Expliquer ce que vous aimez (3 phrases).*

1. La maquette fonctionne déjà avec de vraies données de ML.ENERGY, ce qui montre que le projet est faisable.
2. Vous comparez uniquement des modèles mesurés dans la même configuration et vous refusez de mélanger des protocoles différents, ce qui est rigoureux.
3. La démarche de conception est claire, des 10 idées aux 24 esquisses puis aux 3 graphiques retenus, et les infobulles donnent du détail sans surcharger.

> *Expliquer ce que vous auriez fait différemment (3 suggestions).*

1. **Un seul jeu de filtres pour toute la page.** Chaque graphique a ses propres menus : on peut donc comparer des tâches différentes sans s'en rendre compte. La liste « Configuration commune » (« TP 1 / EP 1 / DP 1 · seed 48105 ») est aussi difficile à comprendre. Nous garderions un réglage simple et mettrions le reste dans un mode avancé.
2. **Un tri par consommation, et non par ordre alphabétique, avec une couleur par architecture.** C'est le cas des barres comme de la heatmap. Votre première tâche (trouver les modèles qui consomment le plus ou le moins) se lirait tout de suite.
3. **Les paramètres actifs pour la taille des bulles, ou les deux valeurs.** Qwen 3 30B A3B a 30 milliards de paramètres, mais seulement 3 milliards sont actifs. Sa bulle est presque aussi grande que celle de Qwen 3 32B, alors qu'il consomme près de deux fois moins (0,17 Wh contre 0,31 Wh par requête en conversation, sur H100).

> *Expliquer ce que vous aimeriez voir (3 suggestions).*

1. **Un bouton « par requête / par token ».** En conversation, Nemotron Nano 12B consomme 0,24 Wh par requête sur B200 contre 0,10 Wh sur H100. Mais ses réponses y sont presque trois fois plus longues (1 338 tokens contre 466). Par token, c'est finalement le B200 qui consomme un peu moins.
2. **L'effet du nombre de requêtes en parallèle, avec une courbe ou un curseur.** En conversation, pour Qwen 3 235B A22B Instruct (bf16) sur 4 GPU B200, l'énergie par requête passe de 1,55 Wh (8 séquences maximum) à 0,06 Wh (4 096 séquences), soit environ 27 fois moins.
3. **Une vue H100 / B200 côte à côte**, par exemple deux barres ou deux points reliés pour chaque modèle. Votre troisième tâche est de comparer un même modèle selon le matériel, mais la maquette n'affiche qu'un GPU à la fois. Votre code contient d'ailleurs déjà un mode de comparaison H100/B200 (mode `"gpu"` dans la fonction `render()` de `app.js`) qui n'est pas affiché : il suffirait de l'activer.