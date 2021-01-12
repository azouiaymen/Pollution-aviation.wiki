# Pollution & aviation 

## Présentation du projet

En France, malgré une tendance à l'amélioration de la qualité de l'air au cours des vingt dernières années, les valeurs limites ne sont toujours pas respectées dans plusieurs zones. La pollution atmosphérique représente aujourd'hui le premier sujet de préoccupation environnementale des Français. Cependant plusieurs facteur contribue à ce fait , en premier lieu l’évolution exponentielle des transports principalement aérien avec la création de compagnie arienne low-cost. 

De ce fait a travers ce projet nous allons essayer de démontrer cette évolution ainsi que son impact sur la qualité de l'air et donc sur l’atmosphère planétaire ainsi que la santé de l'homme et comment le trafic aérien a-t-il influencé la pollution de l'air

### À qui s'adresse la visualisation 

Cette visualisation a pour but d'afficher le taux de pollution emmis par chaque vol, ainsi que l’évolution du taux de gaz emis par les avions
(PM25 NO2 NO3) dans certains régions ou certaines villes de France en relation avec le nombre de vol journalier ( par exemple démontrer que la crise du covid 19 a eu un effet assez positif sur la qualité de l'air à cause de la baisse subite du nombre de vol journalier) , identifier les types d'avions (types de moteurs) qui polluent le plus et proposer des alternatives.

La visualisation s'adresse à des utilisateurs variés, allant de personnes simplement curieuses à d'éventuels professionels cherchant des données / réalisations pouvant servir de base à leurs travaux.

## Jeux de donnés et Travaux important liés au projet
lien vers des jeux de données : 
 - https://www.airparif.fr/etat-air/bilan-annuel-cartes: 
   bilan annuel du taux de la repartition de gaz différents (poussière,No2,benzène en ile de France) sur plusieurs années
   seul défaut c'est que ça représente la pollution que sur la région Parisienne.

 - https://www.gouvernement.fr/risques/pollution-de-l-air 

 - https://atmo-france.org/les-donnees/ : ce jeu de données donne accès à de informations relatives à l'émission de polluants pour chaque région de france (accessibles en cliquant sur ladite région). Notre intention première est de réutiliser les données de chaue régions pour une visualisation ciblée sur les polluants émis par les avions. 

 - https://aqicn.org/data-platform/register/?fbclid=IwAR3zROhce7YKS473CZb0mpBUr8lehZsWnEGIk_wjajVQ705wtZY_uV5_avI  donne accès à une base de données mondiale sur la qualité de l'air en sélectionnant une zone spécifique (ex: lyon périphérique, tunnel de la croix rousse), ffre plus de précision que la base précédente mais ne permet à priori pas de cibler les zones oû se concentrent les arrivages et départs aérien (pas possible de sélectionner de zone comme "Lyon St Exupéry par exemple".



## Projets semblables 
 - https://aqicn.org/map/france/fr/
 - https://eco-calculateur.dta.aviation-civile.gouv.fr/ 
        Calculateur en ligne donnant une estimation d'émission de gazs à effet de serre par passager pour un trajet en avion donné. Les résultats sont résumés dans un tableau à doule entrée incluant l'émission totale (vol + production/distribution du carburant) et la part d'émission représentée par un passager dans ce total. Un défaut est le manque de visuel qui se limite à ce tableau. Les résultats seraient sûrement plus frappant sous la forme d'un diagramme (camembert ou similaire) combiné à à une représentation cartographique afin de permettre aux utilisateur d'éventuellement mieux évaluer la distance parcourue et les émissions en résultant. Un équivalent peut également être fait avec les consommations annuelles d'un français en gaz (chauffage etc..) en quantifiant l'émission avec des symboles (par exemple avec une silhouette pour représenter la consommation annuelle d'un français comme unité).

- https://flightradar.live/fr/ est une visualisation en temps réel du traffic aérien dans le monde. Il est possible d'avoir plus de précision en zoomant sur la carte. Les vols sont représentés un par un par des petit symboles d'avion. Ces symboles suivent le trajet effectué par le vrai vol et il est possible d'accéder à ses information en survolant son symbole avec la souris. L'idée de représentation des vols peut être réutilsée dans notre projet mais les symboles utilisés(même si ils sont minimalistes) deviennent très vite un probleme pour la fluidité / lisibilité en raison du nombre important d'information représenté. Il serait envisageable de simplifier cette visualisation en représentant plus simplement les trajets (sous forme d'axes principaux dont la couleur varie selon la quantité de vols sur cet axe à un moment t) pour permettre d'avoir une vue d'ensemble plus agréable à l'oeil. 

- http://dataviz.julessauvinet.fr/project : est une visualisation faite pour consulter l’évolution des émissions de polluants des pays de l'Union Européenne, et les comparer aux mesures disponibles, elle est faite sur toute la carte du monde (très petite donc illisibles) sur plusieurs années , mais l'étude a été faite sur les 28 pays d'Union Européenne, ces derniers sont représentés avec des checkbox, pour choisir un pays il faut activer la case, ce qui surcharge la surface de la visualisation, il y a aussi une possibilité de Choisir le polluant et la mesure souhaitée; le résultat est représenté sous forme d'un heatmap.il serait envisageable de simplifier l'affichage en représentant la visualisation sous forme de "bar chart" au lieu de la carte et s'intéresser seulement au 28 pays.
 
## Organisation

Pour le moment les moyens que nous utilisons pour communiquer sont essentiellement discord ainsi que la messagerie Lyon 1.

les sessions de travail hors tp seront listées ci dessous :

#### 15/11/2020:

- recherche de la base de donnés .
- partage des taches .

#### 25/11/2020:

- recherche de projet semblable .
- recherche de visualisation pouvant ressemblé a ce qu'on recherche.

#### 30/11/2020:

- document de cadrage.
- réalisation de premiere esquisse pour le site.
- mise en accord sur le type de representation qu'on va utiliser.
- toujours a la recherche d'une base de donnés convenable vu le manque de base sur internet.

#### 08/12/2020 : 

- peer review.
- premier html (squelette) sur lequelle va se baser le site.

#### 20/12/2020 :

- création d'une premiére base de donnés apres netoyage (en python) de ces derniére .
- implementation de la page gitpages.
- integration de jekyl sur cette derniére. 

#### 28/12/2020 :

- premiére visualisation (carte de france) .
- implementation d'un line chart .

#### 31/12/2020 :

- refonte du site , mise a jour du css ainsi que l'index.html .
- modification de la visualisation car faute de donnés la visu n'avait pas beaucoup de sens .

#### 02/01/2021 :

- ajout de nouvelle base de donnés.
- reimplementaion du line chart .
- identation du code ainsi qu'un reformatage , création d'un fichier js a part.

#### 09/01/2021 :

- ajout de la fonctionnalité du zoom dans le shema.
- finalisation de la carte de france .
- ajout d'un ederniére visualisation en cours ( calculateur d'émission de carbonne ) .
- début de rapport .

#### 12/01/2021 :

- mise en page du git .
- merge du code dans la branch graphe en attendant la finalisation de la visualisation pour le merge dans le main .

Ces rôles ne sont pas exclusifs, et il est attendu que tout le monde contribue à la conception et au code des visualisations, cependant lors du développement du projet les taches de chacun seront plus spécifiées ( cela va être visible grâce au commit que chacun aura effectué).

## Esquisses

vous pouvez trouver les premières esquisses dans le dossier `init/esquisses` cependant cela ne représente pas forcément le rendu final du projet, ça représente seulement une idée sur le rendu final 

## membre du Groupe

- Azoui Aymen p1612255 

- Saidj Lydia  p1811125

- Bouiche Ryma  p1707475

- Toinon Vincent  p1408764