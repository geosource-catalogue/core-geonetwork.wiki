# Code source

* Dépôt : git@github.com:geosource-catalogue/core-geonetwork.git
* Branche : geosource-odata


# Compilation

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

* https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/classes/setup/sql-odata/migrate.sql

# Configuration LDAP

La connexion entre le catalogue est le LDAP est définie ici : https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security.properties#L9.

Le mail est utilisé pour authentifié les utilisateurs (cf. https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security.properties#L18). 

L'authentification se fait via le LDAP SIE. Pour cela 
https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security-ldap.xml#L47


Le profil de l'utilisateur est renseigné dans l'attribut **description** de l'utilisateur LDAP. La correspondance des profils est définie ici : https://github.com/geosource-catalogue/core-geonetwork/blob/geosource-odata/web/src/main/webapp/WEB-INF/config-security/config-security-ldap.xml#L84


# Services utilisés par le Back Office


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
