### Objectifs

Le but de ce projet est de réaliser une application Firefox OS permettant de sélectionner un itinéraire et de le suivre en temps réel avec recalcul si nécessaire. Toute l'application et les données qu'elle utilise doivent être libres ; l'application sera placée sous license CC-BY-NC-SA.

 Cette application est susceptible d'être publiée sur le [Market Place de Firefox OS](https://marketplace.firefox.com/?lang=fr-fr)

### Contraintes

Les contraintes sont les suivantes:
* Les cartes utilisées sont celles d'[Open Street Map](http://openstreetmap.fr/)
* Ces cartes doivent pouvoir être utilisées en ligne ou hors ligne
Si le smartphone est connecté à un réseau, on ira chercher les cartes sur Internet
Si le smartphone n'est pas connecté à un réseau, on ira chercher les cartes sur la carte SD du téléphone
* Bien sur l'application doit être responsive puisquelle doit s'afficher sur smartphone

Du fait des contraintes technologiques imposées par Firefox OS ( Javascript est le seul langage de programmation possible ), il faut trouver les librairies Javascript permettant l'affichage des cartes, le calcul de l'itinéraire, le géocodage et la récupération du signal GPS.

### Environnements

Le choix s'est porté sur l'environnement Leaflet qui fournit ces quatre fonctionnalités:
* Affichage des cartes Open Streetmap : [Leaflet](http://leafletjs.com/)
* Calcul des itinéraires : [Leaflet Routing Machine](http://www.liedman.net/leaflet-routing-machine/)
* Géocodage : [Leaflet Control Geocoder](https://github.com/perliedman/leaflet-control-geocoder)
* Récupération du signal GPS : [Leaflet GPS](https://github.com/stefanocudini/leaflet-gps)