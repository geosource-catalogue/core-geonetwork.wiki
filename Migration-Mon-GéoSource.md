# Création de base de données

Les scripts SQL de création de base de données.

```
create-db-postgres.sql
data-db-default.sql
-- lang fre et eng
-- compte carmen / mongeosource
```

# Migration base de données


Les scripts SQL suivant doivent être lancés dans l'ordre :

```
v290/migrate/migrate-db-postgres.sql
v290/migrate/migrate-default.sql
v2100/migrate-default.sql
v2110/1-migrate-db-postgres.sql
v2110/2-migrate-default-mongeosource.sql
-- TODO: get harvesters
v2110/3-create-tmp-tables-postgres.sql
v2110/4-copy-to-tmp-default.sql
v2110/5-recreate-old-tables-postgres.sql
```

Les scripts sont disponibles ici : https://github.com/geosource-catalogue/core-geonetwork/tree/develop/web/src/main/webapp/WEB-INF/classes/setup/sql-geosource/migrate



## Vérification des settings


Vérifier la présence de moissonnage dans un catalogue

```
SELECT count(*), value FROM settings WHERE parentId = 2 GROUP BY value;
```

La table des settings a été fortement modifiée : 
* séparation des paramètres de l'application et de la configuration des points de moissonnage
* changement de strucuture (suppression de l'arborescence).

Il faudra faire attention à la conservation des points de moissonnage.

Si des settings ne sont pas correctement migrées, la commande suivante peut être exécutée :

```
DELETE FROM settings WHERE name NOT LIKE '%/%';
```

Une autre stratégie pourrait consister à recréer la table settings.




## Suppression des langues inutilisées
 
Si conservation uniquement du français et de l'anglais : 
```

DELETE FROM categoriesdes WHERE langid NOT IN ('fre', 'eng');
DELETE FROM groupsdes WHERE langid NOT IN ('fre', 'eng');
DELETE FROM isolanguagesdes WHERE langid  NOT IN ('fre', 'eng');
DELETE FROM operationsdes WHERE langid  NOT IN ('fre', 'eng');
DELETE FROM regionsdes WHERE langid  NOT IN ('fre', 'eng');
DELETE FROM statusvaluesdes WHERE langid  NOT IN ('fre', 'eng');
DELETE FROM cswservercapabilitiesinfo WHERE langid  NOT IN ('fre', 'eng');
DELETE FROM languages WHERE id  NOT IN ('fre', 'eng');
```


# Configurer l'application

Définir les ressources partagées dans web.xml :

```

<init-param>
    <param-name>geonetwork.dir</param-name>
    <param-value>/applications/tomcat/data/data</param-value>
    <!-- Pour chaque noeud, un répertoire /applications/nodes-data/data_<nodeId> sera créé. -->
</init-param>
<init-param>
    <param-name>geonetwork.schema.dir</param-name>
    <param-value>/application/tomcat/webapps/geosource/WEB-INF/data/config/schema_plugins</param-value>
</init-param>
<init-param>
    <param-name>geonetwork.codeList.dir</param-name>
    <param-value>/application/tomcat/webapps/geosource/WEB-INF/data/config/codelist</param-value>
</init-param>
```

Définir l'URL publique du site :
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
            <param-value>localhost,metadatacarmen.brgm-rec.fr</param-value>
        </init-param>

```

# Ajouter un noeud

## Création avec le script

Un script de création permet l'ajout de la configuration pour chacun des noeuds :

```
./node-mgr.sh www-data www-data geosource-1044 jdbc:postgresql://localhost:5432/db_1044 postgres 2
```


## Configuration manuelle :

La configuration d'un nouveau noeud se fait en 2 étapes :

Dans web.xml
 * Ajouter le servlet mapping pour le noeud
```
    <servlet-mapping>
        <servlet-name>gn-servlet</servlet-name>
        <url-pattern>/geosource-8/*</url-pattern>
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
                <prop key="jdbcDataSource.maxIdle">2</prop>
                <prop key="jdbcDataSource.initialSize">2</prop>
                <prop key="jdbcDataSource.Url">jdbc:postgresql://localhost:5432/db_8</prop>
            </props>
        </property>
    </bean>

    <import resource="../config-db/postgres.xml"/>

</beans>
```



