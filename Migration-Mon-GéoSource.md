# Compiler l'application

## Compiler GéoSource

```
git clone git@github.com:geosource-catalogue/core-geonetwork.git
cd core-geonetwork
git submodule init
git submodule update
cp -R maven_repo/* ~/.m2/repository/.
export MAVEN_OPTS="-Xmx1024M -XX:MaxPermSize=1024M"
mvn clean install -DskipTests -Penv-brgm
```

Si des problèmes de compilation portent sur le module web-ui-docs (observé sous windows), désactiver le module :
```
mvn clean install -DskipTests -pl -web-ui-docs
```

TODO:

* geoserver (missing deps)

## Compiler MonGéoSource

Une branche spécifique est disponible pour compiler le WAR de MonGéoSource préconfiguré https://github.com/geosource-catalogue/core-geonetwork/tree/mongeosource. Pour la compiler :

```
git checkout mongeosource
mvn clean install -DskipTests -Penv-brgm -pl -web-ui-docs
```

# Lancer GéoSource avec maven et Jetty


```
cd web 
mvn jetty:run -Penv-dev
```


# Déployer MonGéoSource

Renommer web/target/geonetwork.war en geosource.war et le publier dans Tomcat webapps.


# Création de base de données

Les scripts SQL de création de base de données (https://github.com/geosource-catalogue/core-geonetwork/tree/develop/web/src/main/webapp/WEB-INF/classes/setup/sql/data).

```
create-db-postgres.sql
data-db-default.sql
-- lang fre et eng
-- compte carmen / mongeosource
```

# Migration base de données


Les scripts SQL pour la migration de Mon GéoSource sont accessibles ici https://github.com/geosource-catalogue/core-geonetwork/tree/develop/web/src/main/webapp/WEB-INF/classes/setup/sql-geosource/migrate/mongeosource.

```
cd geosource/WEB-INF/classes/setup/sql-geosource/migrate/mongeosource
./mongeosource-migration.sh admin_1044 db_1044_2014 192.168.6.130 1521
```

## Vérification des settings

La table des settings a été fortement modifiée : 
* séparation des paramètres de l'application et de la configuration des points de moissonnage
* changement de structure (suppression de l'arborescence).

Une table contient une sauvegarde les settings initiales (SettingsBackup).

La migration consiste en la création d'une nouvelle table settings avec les valeurs par défaut de GéoSource. Les points de moissonnages sont migrés dans la table HarvesterSettings mais il sera important de valider les points de moissonnage après migration via l'interface. Le nom, l'identifiant, l'hôte et le port sont récupérés de la configuration du noeud. 



## Suppression des langues inutilisées
 
Lors de la migration seul le français et l'anglais sont conservés.


# Configurer l'application

Définir les ressources partagées dans web.xml :

```
<init-param>
		    <param-name>geonetwork.dir</param-name>
		    <param-value>/applications/geosource/data/data</param-value>
		    <!-- Pour chaque noeud, un répertoire /applications/nodes-data/data_<nodeId> sera créé. -->
		</init-param>
		<init-param>
		    <param-name>geosource.schema.dir</param-name>
		    <param-value>/applications/geosource/tomcat/webapps/geosource/WEB-INF/data/config/schema_plugins</param-value>
		</init-param>
		<init-param>
		    <param-name>geosource.codeList.dir</param-name>
		    <param-value>/applications/geosource/tomcat/webapps/geosource/WEB-INF/data/codelist</param-value>
		</init-param>
		<init-param>
		    <param-name>geosource.resources.dir</param-name>
		    <param-value>/applications/geosource/tomcat/webapps/geosource/WEB-INF/data/resources</param-value>
		</init-param>
```

* copier les thésaurus /applications/apache-tomcat-7.0.47/data/codelist


Définir l'URL publique du site dans le paramètre trustedHost :
```
    <filter>
        <filter-name>springSecurityFilterChain</filter-name>
        <filter-class>jeeves.config.springutil.JeevesDelegatingFilterProxy</filter-class>
        <init-param>
            <param-name>loginService</param-name>
            <param-value>j_spring_security_check</param-value>
        </init-param>
        <init-param>
            <param-name>trustedHost</param-name>
            <param-value>localhost,metadatacarmen.brgm-rec.fr,geosourcemulti.brgm-rec.fr,metadata.carmencarto.fr,metadata.carmen.developpement-durable.gouv.fr,www.mongeosource.fr</param-value>
        </init-param>

```

# Migration des répertoires des données


```
cp -fr /applications/data/8/data/metadata_data /applications/tomcat7/data/data_8/data/metadata_data
```

* copier les logos




# Ajouter un noeud

## Création avec le script

Un script de création permet l'ajout de la configuration pour chacun des noeuds :

```
cd geosource/WEB-INF/node-utils
./node-mgr.sh admin_1044 xyz 1044 jdbc:postgresql://192.168.6.130:1521/db_1044 postgres 2
```


## Configuration manuelle :

La configuration d'un nouveau noeud se fait en 2 étapes :

Dans web.xml
 * Ajouter le servlet mapping pour le noeud
```
    <servlet-mapping>
        <servlet-name>gn-servlet</servlet-name>
        <url-pattern>/1042/*</url-pattern>
    </servlet-mapping>
```

Dans le répertoire node-config, créer un fichier geosource-8.xml
 * Configurer la base de données
```
<?xml version="1.0" encoding="UTF-8"?>
<beans default-lazy-init="true"
  xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:context="http://www.springframework.org/schema/context">

    <import resource="classpath*:/config-spring-geonetwork.xml"/>
    <import resource="../config-db/database_migration.xml"/>

    <context:property-override properties-ref="geosource-8-configuration-overrides" />

    <bean id="nodeInfo" class="org.fao.geonet.NodeInfo">
        <property name="id" value="geosource-8" />
        <property name="defaultNode" value="false" />
    </bean>

    <bean id="geosource-8-configuration-overrides"
        class="org.springframework.beans.factory.config.PropertiesFactoryBean">
        <property name="properties">
            <props>
                <prop key="jdbcDataSource.username">www-data</prop>
                <prop key="jdbcDataSource.password">www-data</prop>
                <prop key="jdbcDataSource.maxActive">2</prop>
                <prop key="jdbcDataSource.maxIdle">0</prop>
                <prop key="jdbcDataSource.initialSize">0</prop>
                <prop key="jdbcDataSource.Url">jdbc:postgresql://localhost:5432/db_8</prop>
            </props>
        </property>
    </bean>

    <import resource="../config-db/postgres.xml"/>

</beans>
```


# FAQ

### Exception au lancement "write.lock" ?

```
java.lang.RuntimeException: org.apache.lucene.store.LockObtainFailedException: Lock obtain timed out: NativeFSLock@/applications/apache-tomcat-7.0.47/data/data_1043/index/taxonomy/write.lock
```

* Arrêter le serveur
* Supprimer les write.lock
```
find . -name write.lock -exec rm -fr {} \;
```
* Relancer.

### Les bases de données sont-elles bien migrées ?

* Vérifier la version de la table Settings:

```
for db in `psql -qAt \
  -c "SELECT datname FROM pg_database WHERE datname like 'db%' AND datistemplate = false;" postgres` ; \
do \
  echo "Check version in $db"; \
  psql -c "SELECT value FROM settings WHERE name = 'system/platform/version'" $db ; \
  psql -c "SELECT value FROM settings WHERE name = 'system/site/siteId'" $db ; \
done

```


### Problème Java 6

Si
```

java.lang.UnsupportedClassVersionError: jeeves/config/springutil/JeevesContextLoaderListener : Unsupported major.minor version 51.0 (unable to load class jeeves.config.springutil.JeevesContextLoaderListener)
        at org.apache.catalina.loader.WebappClassLoader.findClassInternal(WebappClassLoader.java:2961)
        at org.apache.catalina.loader.WebappClassLoader.findClass(WebappClassLoader.java:1210)
        at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1690)
        at org.apache.catalina.loader.WebappClassLoader.loadClass(WebappClassLoader.java:1571)
        at org.apache.catalina.core.DefaultInstanc
```

Vérifier que Java 7 est bien configuré pour le JAVA_HOME