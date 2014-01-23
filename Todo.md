OnGoing: 

* Vérifier traduction en français
* Relation
 * remettre la fonction XSL de récupération des titres (FXP)
 * test and fix (FGN)
 * revoir le layout des popup (fixed height, and settings for pagination).
 * Display panel features according to schema eg. no support for DC records (dbconfig per schema ?)
* Bbox
 * Polygon from GML ? Pas de GML dans OL3 pour le moment (voir avec Eric, attendre WKT de Tom)
 * Region list - Draw box, select type region, serach on focus (when typehead merge https://github.com/twitter/typeahead.js/pull/390)
 * Translate projection label
* IE8 test and unsupported browser message
* Editor
 * INSPIRE view / only INSPIRE rules
 * Add datetime support
* Admin / change site URL > suggest batch process to update link
* Admin / subtemplate
* Low priority
 * GeoPublisher
 * Add minor edit ?
 * Styling : add confortable/conpact menu to choose editor layout 
 * Tooltip destroy before unload ?
* How to doc ? https://github.com/geonetwork/core-geonetwork/wiki/Documentation-improvement


GeoNetwork mini-codesprint:

* Region list only return labels in english - should return label in all available language http://localhost:8080/geonetwork/srv/eng/regions.list@json?categoryId=http://geonetwork-opensource.org/regions%23country&
* Proxy NPE in develop
* Save settings on startup, lucene optimizer warning
* Search / force reopen & NRT
* Cleaning old UI




Done:
* Check a record exist when editor loads
* Charger relation et validation qu'une fois l'éditeur chargé.
* Discuss tooltip, css class prefix
* Multinode
 * Harvesting run does not work
* Multilingual
* INSPIRE view
* Keyword Add search on autocompletion
* Add language autocompletion
* Add country autocompletion
* Add up and down button
* Autogrow textarea
* Mise en page (un bouton +, checkboxes are big)
* type: Source
* type: catalogue d'attributs
* thumbnail / upload / add desc field ?

