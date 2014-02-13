## OnGoing: 

* Bbox
 * Polygon from GML ? Pas de GML dans OL3 pour le moment (voir avec Eric, attendre WKT de Tom)
 * Region list - Draw box, select type region, serach on focus (when typehead merge https://github.com/twitter/typeahead.js/pull/390)
 * Translate projection label
* Editor
 * Add datetime support
* Low priority & nice to have
 * Add minor edit ?
 * Styling : add comfortable/cozy/compact menu to choose application layout - current looks like a comfortable mode
* How to doc ? https://github.com/geonetwork/core-geonetwork/wiki/Documentation-improvement


***

## GeoNetwork mini-codesprint:

* Region list only return labels in english - should return label in all available language http://localhost:8080/geonetwork/srv/eng/regions.list@json?categoryId=http://geonetwork-opensource.org/regions%23country&
* Proxy & multinode mode : http://localhost:8080/geonetwork/proxy?url=http%3A%2F%2Fwww.ifremer.fr%2Fgeonetwork%2Fsrv%2Ffr%2Fcsw%3Fservice%3DCSW%26version%3D2.0.2%26REQUEST%3DGetCapabilities
* Save settings on startup, lucene optimizer warning
* Search: 
 * force reopen & NRT
 * cache suggestion
* Login by email
* JS : 
 * production mode in wro4j, 
 * improve CSS compilation
 * minify lib with apps to have 1 file only.
 * use cache for angular templates https://github.com/geoadmin/mf-geoadmin3/blob/master/src/TemplateCacheModule.mako.js
 * organize commons service/directives (move, rename etc..)
* Cleaning old UI
* Documentation



***




## Done:

* IE8 test and unsupported browser message
* Admin / subtemplate
* INSPIRE view / don't drop element of complex element (eg. specification)
* Admin / change site URL > suggest batch process to update link
* Display panel features according to schema eg. no support for DC records (dbconfig per schema ?)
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

