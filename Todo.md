## GeoNetwork mini-codesprint:

To be reviewed with Jesse (patch available):
* Proxy / does not work on multinode - trigger node change warning. proxy/* should not pass through spring security filter chain ? 
* Login / Migration encodage mot de passe admin_


Other actions:
* CFV editor
* Edition / default tab
* Edition / style autocompletion mots clés all inputs use bootstrap form-control and typeahead should not
* Edition / bbox / zoom to extent when region selected
* Edition / contact / masque popup ne disparait pas 
* Login / wrong password redirect to default node (not to srv) SimpleUrlLogoutSuccessHandler add home?node=1001
* schématron / à vérifier (Etienne)
* Statistique / Requête dans les stats - exception
* Region API / list only return labels in english - should return label in all available language http://localhost:8080/geonetwork/srv/eng/regions.list@json?categoryId=http://geonetwork-opensource.org/regions%23country&
* Search / improve performance (requested for Sextant also) 
 * force reopen & NRT : we can't use NRT when changing status, deleting record, creating record in order to get changes directly in the UI. But not using it slown down the search. It could be nice to force a reopen after some actions.
 * cache suggestion ? (eg. in Sextant suggestion for themes takes time)
* Login / Login by email
* JS : 
 * production mode in wro4j, 
 * improve CSS compilation
 * minify lib with apps to have 1 file only.
 * use cache for angular templates https://github.com/geoadmin/mf-geoadmin3/blob/master/src/TemplateCacheModule.mako.js
 * organize commons service/directives (move, rename etc..)
* Cleaning old UI
* Documentation / readthedocs, doxia, doc js

***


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

## Done:


* Edition / datetime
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

