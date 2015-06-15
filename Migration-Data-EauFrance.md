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


# Services