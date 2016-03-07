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
<br/> <br/>
<code>Fonction : L.marker<code/>

==Cercle==
Pour indiquer la position de l'utilisateur sur la carte avec la fonction suivante : 
<br/> <br/> 
<code>Fonction : L.circle<code/>

==Popups==
Popups sont généralement utilisés pour afficher l'adresse ou se trouve le marqueur :
<br/> <br/> 
<code>Fonction : marker.bindPopup<code/>

==Géolocalisation==
getGeolocalisation est une fonction qui est activé par le clique de l'utilisateur sur la petite flèche située en bas à droite :
<br/> <br/>
<code>Fonction : getGeolocalisation<code/>


===Automatique===
onLocationFound est une fonction qui permet de localiser l'utilisateur lors de l'ouverture de l'application :
<br/> <br/>
<code> Fonction : onLocationFound<code/>

===Récupération d'une adresse===
La fonction chooseAdresse récupère l'adresse, la latitude et la longitude lors du clique de l'utilisateur et l'affiche sur la carte avec un marqueur :
<br/> <br/>
<code> Fonction : chooseAdresse<code/>

==Recherche d'adresse==
La fonction search_adresse récupère la saisie de l'utilisateur est lui propose différentes adresses qui correspond à sa recherche :
<br/> <br/>
<code> Fonction : search_adresse<code/>

Le mécanisme d'autocomplétion a été mis en place pour faciliter l'utilisateur dans la recherche d'une adresse.

==Url==
Une fonction a été créée pour ajouter à l'Url l'adresse, la latitude et la longitude lors du clique de l'utilisateur sur une adresse qui lui est proposée :
<br/> <br/>
<code> Fonction : ...............<code/>


==Lecture du parcours==
La fonction Speech permet de lire le parcours à haute voix pour guider l'utilisateur :
<br/> <br/>
<code> Fonction : Speech <code/>

==Reconnaissance Vocale==
L'utilisateur peut rechercher une adresse oralement :
<br/> <br/>
<code> Fonction : Speech <code/>

==Itinéraire==
L'API routing  :

===Calcule d'itinéraire===

===Etape du parcours===

==Mode offline==