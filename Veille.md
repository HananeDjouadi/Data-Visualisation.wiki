# Veille : analyses de visualisations existantes

Chaque membre du groupe a analysé une visualisation liée au sujet (données, encodage, interactions, critique). La synthèse se trouve dans la [partie 4 du document de cadrage](Document-de-cadrage#4-travaux-connexes-et-inspirations).

## 1. Carte « Le Nuage était sous nos pieds » — analyse 1

[Lire l'analyse (PDF)](veille/analyse-carte-nuage-1.pdf)

## 2. Carte des data centers, des projets et des contestations en France — analyse 2

[Lire l'analyse (PDF)](veille/analyse-carte-nuage-2.pdf)

## 3. Our World in Data — part de l'électricité utilisée par les data centers

**Visualisation :** https://ourworldindata.org/grapher/data-centers-share-electricity-demand
Electricity consumed by data centers given as a share of electricity generation. Data centers power a wide range of digital services, including streaming, messaging and cloud storage. Artificial intelligence (AI) focused data centers are a subset of this electricity consumption.
Share of total electricity demand used by data centers

### Données
Le chiffre n'est pas disponible directement : il est calculé par OWID en divisant deux chiffres qui viennent de deux organismes différents. Le numérateur est l'électricité consommée par les data centers, estimée par l'IEA, et le dénominateur est toute l'électricité consommée dans la région, d'après Ember, un organisme de statistiques sur l'électricité. Une donnée représente une région (ou un pays) pour une année donnée. Il y a 6 grandes régions définies par l'IEA, 2 pays (États-Unis, Chine), le monde, et le monde sans les États-Unis ni la Chine. Pour les années, les données vont de 2020 à 2025, mais 2021 et 2022 manquent. Ce qui est compté est toute l'électricité des data centers, climatisation comprise, pour l'IA comme pour le reste. La limite principale est que les données sont des estimations et pas des mesures. De plus, les sources ne sont pas d'accord : pour 2025, 485 TWh pour l'IEA contre 790 TWh pour l'Energy Institute et S&P Global.

### Encodage visuel
Par défaut, le graphique est une courbe par région, avec 6 entités affichées : États-Unis, Europe, monde, Chine, monde sans les États-Unis ni la Chine, et Afrique.

- L'année est représentée de gauche à droite : c'est un bon choix, car on lit naturellement le temps de gauche à droite.
- Le pourcentage est représenté de bas en haut, de 0 à 5 % : c'est un bon choix, parce que l'œil compare très bien des hauteurs, et l'axe commence bien à 0.
- La région est représentée par la couleur de la courbe et par son nom écrit au bout de la ligne : c'est un bon choix, car on n'a pas besoin d'aller chercher dans la légende.
- Les années disponibles sont marquées par un petit point sur la courbe : c'est un bon choix, mais les points sont très petits.

Mais il y a un problème : comme il n'y a pas de données pour 2021 et 2022, la ligne relie directement 2020 à 2023, comme si l'évolution avait été régulière, alors qu'on n'en sait rien.

### Interactions
On peut changer la forme du graphique : on peut passer d'une courbe à un tableau, à des barres ou à un graphique de pente, mais il n'y a pas de carte. C'est utile, car chaque vue aide à lire autre chose : par exemple, avec les barres, on voit plus vite quelle région consomme le plus en 2025. Quand on survole la courbe, une bulle affiche, pour l'année survolée, les valeurs de toutes les régions affichées, classées de la plus haute à la plus basse. On peut choisir les régions grâce à un panneau à droite, qui liste les 10 entités avec leur valeur 2025 : on peut cocher, décocher, chercher, trier par valeur et filtrer par type. En survolant « IEA », à côté de « Europe (IEA) » ou « Africa (IEA) », une petite carte des 7 régions définies par l'IEA s'affiche. En revanche, aucune interaction ne permet de voir que les sources ne sont pas d'accord sur les chiffres : on ne le découvre qu'en lisant l'article associé au graphique.

### Critique et suggestions d'amélioration
Points forts : les sources sont citées et les données sont téléchargeables gratuitement. Le graphique est facile à lire. Le pourcentage permet de comparer des régions de tailles très différentes, et le choix entre courbe, barres, pente et tableau laisse le lecteur choisir la vue qui l'aide. Enfin, la bulle qui regroupe toutes les régions pour une même année rend la comparaison facile.

Points faibles : d'abord, les grandes régions cachent le vrai problème. Au niveau mondial, 1,5 % semble négligeable, mais les data centers sont concentrés dans quelques endroits où ils pèsent énormément : 23 % de l'électricité en Irlande en 2025. Ce chiffre vient de l'office statistique irlandais, qui mesure la consommation réelle des data centers, alors que les autres valeurs sont des estimations de l'IEA. En faisant des moyennes sur des continents entiers, le graphique fait disparaître ces cas. Ensuite, le graphique donne une fausse impression de précision : les valeurs ont une décimale, sans marge d'erreur, alors que les estimations varient fortement selon les sources. Le titre et le sous-titre se contredisent : le titre parle de la demande d'électricité, le sous-titre de la production. Enfin, des entités qui se recoupent, comme les États-Unis et l'Amérique du Nord, peuvent être affichées ensemble, alors que l'une contient l'autre.

**Ce que j'améliorerais** : une zone autour de chaque courbe pour montrer l'écart entre les sources, des pointillés pour les années manquantes, et un zoom sur les pays quand les données existent.
