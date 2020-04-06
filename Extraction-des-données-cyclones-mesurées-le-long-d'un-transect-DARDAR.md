**OBJECTIF**

L'objectif des développements est de compléter les données cycloniques BestTrack par des données DARDAR.
Les données BestTrack consistent en des mesures effectuées toutes les 6 heures (00, 06, 12 et 18UTC) le long des trajectoires cycloniques.
Les données BestTracks sont archivées dans une base de données.
Les données DARDAR consistent en des fichiers NetCDF contenant des mesures effectuées le long du transect.
Ces mesure sont réalisées au minimum toutes les secondes.
Comme les transects ne se déroulent pas forcément à la date de la mesure cyclonique ou même à la position de la mesure cyclonique, le problème va être de trouver des mesures cycloniques et des mesures DARDAR en correspondance à la fois temporelle et géographique.

**METHODE**

Pour chaque trajectoire cyclonique BestTrack, on extrait de chaque transect tous les points qui sont situés à moins de 3 heures et à moins de 1000 km de la trajectoire en question.
Si de tels points existent, alors ils sont situés temporellement entre deux points consécutifs de la trajectoire cyclone, car les mesures cycloniques sont effectuées toutes les 6 heures.
Le point transect au temps _t_ ne correspondant pas forcément exactement à un des 2 points cycloniques aux temps _t0_ et _t1_ qui l'encadrent temporellement, on détermine les valeurs cycloniques qui seraient observées au temps _t_ par interpolation temporelle entre _t0_ et _t1_.

![schéma interpolation Dardar](http://178.238.226.138/dardar/dardar_principes.png)

**RESULTATS**

Les résultats sont archivées dans la table décrite ici:
[Table des résultats](https://github.com/Dominique974/DARDAR/wiki/Struture-de-la-Table-%22transect_besttrack_matching_with_isobare%22)
