Ce document présente la structure de la table "**transect_besttrack_matching_with_isobare**".
C'est la table des correspondances entre les points des transects satisfaisant le critère (moins de 3H et moins de 1000km d'un point cyclone issu de la besttrack) et les données cycloniques interpolées à la date du point du transect considéré.

lacy=# \d transect_besttrack_matching_with_isobare

* **transect** : nom du fichier transect (fichier de type NetCDF) contenant les informations DARDAR et dont un des points au moins se situe à moins de 1000km et moins de 3H d'au moins un point relevé dans la base des trajectoires cycloniques élaborée par le CMRS de La Réunion (Météo-France)
* **saison** : numéro de la saison cyclonique contenant au moins un système dépressionnaire satisfaisant au critèré (moins de 3H et moins de 1000km) énoncé ci-dessus.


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