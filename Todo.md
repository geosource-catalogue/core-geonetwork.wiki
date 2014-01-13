Ongoing: 

* New metadata / hide group if only one
* Vérifier traduction en français
* Relation
 * remettre la fonction XSL de récupération des titres
 * Display panel features according to schema eg. no support for DC records (dbconfig per schema ?)
* Bbox
 * Conf background map + proj en db
 * change in left trigger change in bottom !
 * tabindex
 * Projection WGS systématique pour le stockage
 * Radio avec n projection (avec config dans l'admin)
 * Bbox as point https://github.com/geonetwork/core-geonetwork/issues/275
 * Polygon from GML ?
 * No label for input (there is placeholder) ?
 * Multiple bboxes > map overlays and wrongly placed
 * Region list (from thesaurus ?) check region API http://trac.osgeo.org/geonetwork/wiki/ExtendedRegions
 * Bbox editor for DC records
* Admin / subtemplate
* IE8 test and unsupported browser message
* Check a record exist when editor loads
* Suggestion on the right panel: refresh form
* Editor
 * Add datetime support
* Tooltip 
 * destroy before unload ?
 * Improve (does not disappear always)
* Low priority
 * GeoPublisher
 * Add minor edit ?
 * prefix css class .onlinesrc-container 
 * Styling : add confortable/conpact menu to choose editor layout 
* How to doc ? https://github.com/geonetwork/core-geonetwork/wiki/Documentation-improvement


Question:
* Online source / inline form / provide upload button ? or only in related resource

Done:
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

Bugs to fix in GN:
* Region list only return labels in english - should return label in all available language http://localhost:8080/geonetwork/srv/eng/regions.list@json?categoryId=http://geonetwork-opensource.org/regions%23country&
