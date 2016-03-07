=Spécifications techniques détaillées=

La spécification technique est la description de l'implémentation de la solution.


==Généralité==

* Les cartes utilisées sont celles d'[Open Street Map](http://openstreetmap.fr/)

Le choix s'est porté sur l'environnement Leaflet qui fournit ces quatre fonctionnalités:
* Affichage des cartes Open Streetmap : [Leaflet](http://leafletjs.com/)
* Calcul des itinéraires : [Leaflet Routing Machine](http://www.liedman.net/leaflet-routing-machine/)
* Géocodage : [Leaflet Control Geocoder](https://github.com/perliedman/leaflet-control-geocoder)
* Récupération du signal GPS : [Leaflet GPS](https://github.com/stefanocudini/leaflet-gps)

==Standard de la carte==
Par défaut toutes les interactions de la souris et tactiles sur la carte sont permis, et il a un zoom et d'attribution des contrôles.

==Marqueur==
On peut ajouter facilement un marqueur au clique de l'utilisateur sur la carte grâce à la fonction :
L.marker

==Cercle==
Pour indiquer la position de l'utilisateur sur la carte avec la fonction suivante : 
L.circle

==Popups==
Popups sont généralement utilisés pour afficher l'adresse ou se trouve le marqueur :
marker.bindPopup

==Géolocalisation==
getGeolocalisation est une fonction qui est activé par le clique de l'utilisateur sur la petite flèche située en bas à droite  

===Automatique===
onLocationFound est une fonction qui permet de localiser l'utilisateur lors de l'ouverture de l'application 

===Récupération d'une adresse===
La fonction chooseAdresse récupère l'adresse, la latitude et la longitude lors du clique de l'utilisateur et l'affiche sur la carte avec un marqueur 

==Recherche d'adresse==
La fonction search_adresse récupère la saisie de l'utilisateur est lui propose différentes adresses qui correspond à sa recherche 
Le mécanisme d'autocomplétion a été mis en place pour faciliter l'utilisateur dans la recherche d'une adresse.

==Url==
Une fonction a été créée pour ajouter à l'Url l'adresse, la latitude et la longitude lors du clique de l'utilisateur sur une adresse qui lui est proposée  

==Lecture du parcours==
La fonction Speech permet de lire le parcours à haute voix pour guider l'utilisateur. 

==Reconnaissance Vocale==
L'utilisateur peut rechercher une adresse oralement 

==Itinéraire==
L'API routing 

===Calcule d'itinéraire===

===Etape du parcours===

==Mode offline==