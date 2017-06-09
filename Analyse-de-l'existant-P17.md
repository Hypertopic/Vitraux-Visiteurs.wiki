# Analyse de l'existant
[http://vitraux-visiteurs.hypertopic.org/](http://vitraux-visiteurs.hypertopic.org/)
## I - Fonctionnalités existantes
* Listing des parcours à thème
* Barre de recherche pour filtrer par 
* thème (ex : “histoire de l’art”)
* titre (ex : “selon”)
* distance (ex: “140 “) => étrange car il faut connaître la distance exacte
* le temps (ex : “41 heures”) => étrange car il faut connaître la durée estimée par google map
* Voir quelques détails sur le parcours à effectuer
* le chemin sur une carte interactive (Google Map)
* la durée
* la distance
* les lieux du parcours
* Consulter les vitraux d’un lieu du parcours en cliquant sur les marqueurs (listing)
* Photo
* Titre
* Thème (histoire de l’art par exemple)
* Artiste
* “Titre de son histoire”
* Personnages
* Référence du vitrail ?? (ex: SR A, SR 006 e, ...)
 
## II - Problèmes
* Barre de scroll sur la page principale est cachée par la barre de navigation
* Pagination absente sur la page principale
* Distance et durée du parcours non calculés si on a pas cliqué sur le parcours
* Distances et durées calculées non limitées (ex: 200 km pour 43h)
* Il y a des parcours avec “0 vitraux”
* il y a des parcours avec “1 vitraux” (déjà c’est 1 vitrail pas 1 vitraux) => pas vraiment un parcours vu qu’il n’y a qu’un seul vitrail
* Dans le listing des parcours, tous les titres commencent par “Parcours” => inutile car on est dans la liste des parcours donc on sait que c’est des parcours
* Dans la page de description détaillée d’un vitrail, la flèche de retour en arrière ne fonctionne pas
* La photo des vitraux est trop petite dans leur description détaillée
* Les parcours démarrent tous de Troyes et non de la position actuelle de l’utilisateur
* quota de requêtes sur Google Map ( et aucun indicateur ne signale que le service ne fonctionne plus )
* Le temps indiqué sur Google Map ne prend pas en compte les temps d’arrêts à chaque vitrail
