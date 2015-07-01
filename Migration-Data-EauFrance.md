# Code source

* Dépôt : git@github.com:geosource-catalogue/core-geonetwork.git
* Branche : geosource-odata


# Compilation de l'application

```
git clone git@github.com:geosource-catalogue/core-geonetwork.git
cd core-geonetwork
git checkout -b geosource-odata origin/geosource-odata
git submodule init
git submodule update
cp -R maven_repo/* ~/.m2/repository/.
export MAVEN_OPTS="-Xmx1024M -XX:MaxPermSize=128M"
mvn clean install -DskipTests
```

Si des problèmes de compilation portent sur le module web-ui-docs (observé sous windows), désactiver le module :

```
mvn clean install -DskipTests -pl -web-ui-docs
```

Le WAR est également disponible ici: http://file.titellus.net/geosource/3.0.x/

# Base de données

* Sauvegarder
* Configurer la connexion à la base de données
 * Le type de base de données est défini ici https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-node/srv.xml#L22
 * La connexion là https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-db/jdbc.properties

Pour procéder à la migration des bases de données de la version précédente, utiliser le script suivant : https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/classes/setup/sql-odata/migrate.sql

**Lancer l'application après la migration de la base de données**.




# Configuration LDAP

La connexion entre le catalogue est le LDAP est définie ici : https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security.properties#L9.

Le mail est utilisé pour authentifié les utilisateurs (cf. https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security.properties#L18). 

L'authentification se fait via le LDAP SIE. Pour cela 
https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security-ldap.xml#L47


Le profil de l'utilisateur est renseigné dans l'attribut **description** de l'utilisateur LDAP. La correspondance des profils est définie ici : https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security-ldap.xml#L84




## Migrer les fiches ISO19139 profil France vers ISO19139

Vérifier la présence de fiche dans le profil France : http://localhost:8080/geonetwork/srv/eng/q?_schema=iso19139.fra&_isTemplate=y%20or%20n&fast=index

Supprimer ou migrer les fiches. Dans le cas de la migration :

* Sauvegarder la base !
* Se connecter avec un compte Admin
* Rechercher toutes les fiches à traiter (eg. schema iso19139.fra) http://localhost:8080/geonetwork/srv/eng/q?_schema=iso19139.fra&_isTemplate=y or n&summaryOnly=true
* Selectionner tout http://localhost:8080/geonetwork/srv/eng/metadata.select?selected=add-all
* Exécuter http://localhost:8080/geonetwork/srv/eng/metadata.batch.processing?process=to19139
* Progress report http://localhost:8080/geonetwork/srv/eng/metadata.batch.processing.report
* Attendre la fin
* En base de donnée

```
UPDATE metadata SET schemaid = 'iso19139' WHERE schemaid = 'iso19139.fra';
```

Vérifier la migration
```
select * from metadata where data like '%FRA_Dat%'
```


* Dans l'administration du catalogue, réindexer le contenu.



# Services utilisés par le Back Office

Cette section indique les changements pour les différents services utilisés par le back.


## CSW

* Accès au service CSW / Pas de changement
 * http://data.eaufrance.fr/geosource/srv/fre/csw
 * http://data.eaufrance.fr/geosource/srv/fre/csw-publication

## Connexion, utilisateurs et groupes

* Authentification / Pas de changement
 * http://data.eaufrance.fr/geosource/j_spring_security_check


* Information sur l'utilisateur / Remplacer (fait dans CatalogImpl.java)
 * http://data.eaufrance.fr/geosource/srv/fre/xml.info?type=me
 * par http://data.eaufrance.fr/geosource/srv/fre/info?type=me"


* Liste des groupes 
 * Remplacer l'URL du service
  * http://data.eaufrance.fr/geosource/srv/fre/xml.info?type=groups
  * par http://data.eaufrance.fr/geosource/srv/fre/info?type=groupsIncludingSystemGroups
  * ou http://data.eaufrance.fr/geosource/srv/fre/info?type=groups
 * Changement de format dans la réponse (fait dans GroupDigester.java) : 
```
<info>
<groups>
<group id="-1">
<name>GUEST</name>
```
est maintenant (ie. "group" sans "s")
```
<info>
<group>
<group id="-1">
<name>GUEST</name>
```


## Thésaurus

* Page d'accueil / Possible mais plus simple d'utiliser http://data.eaufrance.fr/geosource/
 * http://data.eaufrance.fr/geosource/srv/fre/home

* Thésaurus / Pas de changement mais il est préférable de remplacer (fait dans CatalogImpl.java)
 * http://data.eaufrance.fr/geosource/srv/fre/xml.thesaurus.getList
 * par http://data.eaufrance.fr/geosource/srv/fre/thesaurus car le service xml.thesaurus.getList sera supprimé dans une version future. La réponse du service ne présente que des éléments en plus.

Ajouter 

```
getThesaurusKeywords.setHeader("Accept", "text/plain");
```

* Recherche de mots clés / Remplacer (fait dans CatalogImpl.java)
 * http://data.eaufrance.fr/geosource/srv/fre/xml.search.keywords?pNewSearch=true&pTypeSearch=1&pMode=searchBox&pKeyword=*&pThesauri=external.theme.sie.typologie.milieu
 * par http://data.eaufrance.fr/geosource/srv/fre/keywords?pNewSearch=true&pTypeSearch=1&pMode=searchBox&pKeyword=*&pThesauri=external.theme.sie.typologie.milieu car le service xml.search.keywords sera supprimé dans une version future.


## Gestion des fiches 



* Accès aux fiches / Remplacer (fait dans OpenData-Services/pom.xml)
 * http://data.eaufrance.fr/geosource/apps/search/#uuid=
 * Par http://data.eaufrance.fr/geosource/srv/eng/catalog.search#/metadata/6d27151b-5a74-4d3c-914e-8df2081bc857

* Publication des fiches / Remplacer (fait dans CatalogImpl.java)
 * http://data.eaufrance.fr/geosource/srv/fre/metadata.admin?"+droits+"&_1_0=on&uuid=" + id
 * http://data.eaufrance.fr/geosource/srv/fre/metadata.admin?"+droits+"&uuid=" + id
 * http://data.eaufrance.fr/geosource/srv/fre/md.privileges.update?"+droits+"&uuid=" + id

Option suivante ne fonctionne pas car pas d'id interne côté back
 * par http://data.eaufrance.fr/geosource/srv/fre/md.publish?ids=1074 et http://data.eaufrance.fr/geosource/srv/fre/md.unpublish?ids=1074


### Transferts de privilèges

* Remplacer xml.ownership.editors par admin.ownership.editors (fait dans CatalogImpl)
* Remplacer xml.ownership.groups par admin.ownership.groups (fait dans CatalogImpl)
* Remplacer xml.ownership.transfer par admin.ownership.transfer (fait dans CatalogImpl)

 
### Divers

* Indicateurs / Pas de changement
 * http://data.eaufrance.fr/geosource/srv/fre/q?fast=index&summaryOnly=true"
 * TODO: Vérifier la liste des facettes ?


* Liste des langues / Pas de changement
 * http://data.eaufrance.fr/geosourcesrv/fre/isolanguages

* Fils RSS

Spécifiquement pour dataEauFrance, consommé par le Front Office (data.eaufrance.fr), il y a ce service  (mail de N.Dhuygelaere du 10/04/2015) : 
* http://www.data.eaufrance.fr/geosource/srv/fre/rss.latest?georss=simplepoint
* A remplacer par http://www.data.eaufrance.fr/geosource/srv/fre/rss.search?sortBy=changeDate?georss=simplepoint


Note: il y a une redirection - modif optionnelle.


* Spécifiquement pour data BRGM : 
```
Stat nombre fiches par user : OpenData-Application\GeoSource\config-statistics.xml
URL des services cf class : OpenData-Referentiel\src\main\java\fr\brgm\geosource\csw\client\impl\CatalogImpl.java
```


A noter, tous les services peuvent être appellé avec un paramètre en plus "_content_type=json" pour obtenir une réponse au format JSON si besoin.


# Requête eXalead

A vérifier lors de la mise en recette.

```
SELECT id, uuid, data AS xmlContent FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) != 'service'

SELECT id FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[ ['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) != 'service'

SELECT id, uuid, data AS xmlcontent FROM geosource.metadata WHERE id=$id

Service meta données de service (plateforme de publication = « carmen like »)
SELECT id, uuid, data AS xmlContent FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[ ['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) = 'service'

SELECT id FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[ ['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) = 'service'

SELECT id, uuid, data AS xmlcontent FROM geosource.metadata WHERE id=$id
```

# Pour DataEauFrance : 

```
SELECT id, data AS xmlContent FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[ ['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) != 'service'

SELECT id FROM geosource.metadata m INNER JOIN geosource.operationallowed op ON (m.id = op.metadataid) WHERE op.groupid = 1 AND op.operationid=0 AND cast((xpath('/gmd:MD_Metadata/gmd:hierarchyLevel/gmd:MD_ScopeCode/@codeListValue',xmlparse(DOCUMENT data),ARRAY[ ['gmd','http://www.isotc211.org/2005/gmd'] ]))[1] AS text) != 'service'

SELECT id, data AS xmlcontent FROM geosource.metadata WHERE id=$id
```


## Stats

```
<service name="stat.userProduct">
42	
            <output sheet="statistics/user-product.xsl">
43	
                <call name="userProduct" class="jeeves.services.db.Select">
44	
                    <param name="db" value="main-db"/>
45	
                    <param name="query"
46	
                        value="select count(owner) as total, username from metadata as m INNER JOIN users as u ON m.owner = u.id group by owner, username order by total desc"
47	
                    />
48	
                </call>
49	
            </output>
50	
        </service>
```