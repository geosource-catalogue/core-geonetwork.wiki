## OnGoing: 

* Vérifier traduction en français
* Relation
 * test and fix (FGN)
 * display attach service for dataset only and vice versa 
 * revoir le layout des popup (fixed height, and settings for pagination).
* Bbox
 * Polygon from GML ? Pas de GML dans OL3 pour le moment (voir avec Eric, attendre WKT de Tom)
 * Region list - Draw box, select type region, serach on focus (when typehead merge https://github.com/twitter/typeahead.js/pull/390)
 * Translate projection label
* IE8 test and unsupported browser message
 * Relation, suggestion panel / valid popup does nothing
 * Scrollspy does nothing on click
* Editor
 * Add datetime support
 * Fix Tooltip display
* Low priority & nice to have
 * GeoPublisher
 * Add minor edit ?
 * Styling : add confortable/conpact menu to choose editor layout 
 * Tooltip destroy before unload ?
 * Choose region type in draw bbox
* How to doc ? https://github.com/geonetwork/core-geonetwork/wiki/Documentation-improvement


***

## GeoNetwork mini-codesprint:

* Region list only return labels in english - should return label in all available language http://localhost:8080/geonetwork/srv/eng/regions.list@json?categoryId=http://geonetwork-opensource.org/regions%23country&
* Proxy NPE in develop also on home page
```
java.lang.NullPointerException
	at com.google.common.base.Preconditions.checkNotNull(Preconditions.java:192)
	at com.google.common.net.PercentEscaper.escape(PercentEscaper.java:160)
	at jeeves.config.springutil.MultiNodeAuthenticationFilter.doFilter(MultiNodeAuthenticationFilter.java:70)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:342)
	at org.springframework.security.web.authentication.logout.LogoutFilter.doFilter(LogoutFilter.java:105)
	at org.springframework.security.web.FilterChainProxy$VirtualFilterChain.doFilter(FilterChainProxy.java:342)	
```

* Save settings on startup, lucene optimizer warning
* Search / force reopen & NRT
* Cleaning old UI



***




## Done:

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

