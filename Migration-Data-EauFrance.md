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


```
1/ Les URL GeoSource que l’application back utilise :
http://data.eaufrance.fr/geosource/apps/search/#uuid=
srv/fre/csw
srv/fre/csw-publication
j_spring_security_check
srv/fre/home
srv/fre/xml.thesaurus.getList

initialiserGroupeDefaut :
srv/fre/xml.info?type=groups

recupererListeMotCleThesaurus :
urlGeosource
+ "srv/fre/xml.search.keywords?pNewSearch=true" 
+ "&pTypeSearch=1" 
+ "&pMode=searchBox" 
+ "&pKeyword=*" 
+ "&pThesauri=" + cle);
publierFiche : 
urlGeosource + "srv/fre/metadata.admin?"+droits+"&_1_0=on&uuid=" + id

depublierFiche :
urlGeosource + "srv/fre/metadata.admin?"+droits+"&uuid=" + id

recupererUtilisateurGeosource :
urlGeosource + "srv/fre/xml.info?type=me"

recupererListeIndicateurs :
urlGeosource + "srv/fre/q?fast=index&summaryOnly=true"

rechercherCodeEtLabelLangueISO :
urlGeosource + "srv/fre/isolanguages

2/ 
Spécifiquement pour dataEauFrance, consommé par le Front Office (data.eaufrance.fr), il y a ce service : http://www.data.eaufrance.fr/geosource/srv/fre/rss.latest?georss=simplepoint (mail de N.Dhuygelaere du 10/04/2015)
Spécifiquement pour data BRGM : 
Stat nombre fiches par user : OpenData-Application\GeoSource\config-statistics.xml
URL des services cf class : OpenData-Referentiel\src\main\java\fr\brgm\geosource\csw\client\impl\CatalogImpl.java


```
