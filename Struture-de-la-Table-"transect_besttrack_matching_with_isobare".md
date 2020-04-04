Ce document présente la structure de la table "**transect_besttrack_matching_with_isobare**".
C'est la table des correspondances entre les points des transects satisfaisant le critère (moins de 3H et moins de 1000km d'un point cyclone issu de la besttrack). 
Cette table contient aussi les données cycloniques interpolées à la date du point du transect considéré.

***

lacy=# \d transect_besttrack_matching_with_isobare

***

* **transect** : nom du fichier transect (fichier de type NetCDF) contenant les informations DARDAR et dont un des points au moins se situe à moins de 1000km et moins de 3H d'au moins un point relevé dans la base des trajectoires cycloniques élaborée par le CMRS de La Réunion (Météo-France)
* **saison** : numéro de la saison cyclonique contenant au moins un système dépressionnaire répondant au critère (moins de 3H et moins de 1000km) énoncé ci-dessus.
* **num_depr** : numéro du système dépressionnaire dans la saison définie ci-dessus et répondant au critère (moins de 3H et moins de 1000km) 
* **transect_point_index** : index dans le fichier NetCDF du point du transect défini en première ligne de cette liste
* **transect_timestamp** : time stamp (secondes depuis l'époque unix) du point du transect défini ci-dessus 
* **transect_date** : date au format YYYY-mm-ff HH:MI:SS correspondant au transect_timestamp défini ci-dessus
* **besttrack_date0** et **besttrack_date1** : dates des deux points cyclones de la besttrack encadrant transect_date. En effet la besttrack enregistre les données des systèmes dépressionnaires toutes les 6 heures. Il y a donc toujours 6h de différence entre besttrack_date0 et bestttrack_date1
* **besttrack_latitude** et **besttrack_longitude** : coordonnées du point cyclone interpolé linéairement entre besttrack_date0 et besttrack_date1 pour correspondre à la date transect_date
* **besttrack_reventmax **: rayon (en km) de vent maximum interpolé linéairement entre les rayons de vent maximum relevées aux dates besttrack_date0 et besttrack_date1 pour correspondre à la date transect_date.
* **roci** : rayon (en km) de la dernière isobare fermée interpolé linéairement entre les rayons des dernières isobares fermées relevés aux dates besttrack_date0 et besttrack_date1 pour correspondre à la date transect_date.
distance : distance (en km) entre le point transect d'indice transect_point_index et le segment de trajectoire cyclonique compris entre les points correspondant aux dates  



 



 besttrack_rventmax   | real                        | 
 distance             | real                        | 
 roci                 | real    Table « public.transect_besttrack_matching_with_isobare »

lacy=# \d transect_besttrack_matching_with_isobare
     Table « public.transect_besttrack_matching_with_isobare »
       Colonne        |            Type             | Modificateurs 
----------------------+-----------------------------+---------------
 transect             | character varying(400)      | 
 saison               | integer                     | 
 num_depr             | integer                     | 
 transect_point_index | integer                     | 
 transect_timestamp   | real                        | 
 transect_date        | timestamp without time zone | 
 besttrack_date0      | timestamp without time zone | 
 besttrack_date1      | timestamp without time zone | 
 besttrack_latitude   | real                        | 
 besttrack_longitude  | real                        | 
 besttrack_rventmax   | real                        | 
 distance             | real                        | 
 roci                 | real 