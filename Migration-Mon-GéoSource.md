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
    <param-value>/applications/apache-tomcat-7.0.47/data/data</param-value>
    <!-- Pour chaque noeud, un répertoire /applications/nodes-data/data_<nodeId> sera créé. -->
</init-param>
<init-param>
    <param-name>geosource.schema.dir</param-name>
    <param-value>/applications/apache-tomcat-7.0.47/webapps/geosource/WEB-INF/data/config/schema_plugins</param-value>
</init-param>
<init-param>
    <param-name>geosource.codeList.dir</param-name>
    <param-value>/applications/apache-tomcat-7.0.47/webapps/geosource/WEB-INF/data/config/codelist</param-value>
</init-param>
<init-param>
    <param-name>geosource.resources.dir</param-name>
    <param-value>/applications/apache-tomcat-7.0.47/data/resources</param-value>
</init-param>
```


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
            <param-value>localhost,metadatacarmen.brgm-rec.fr,www.mongeosource.fr</param-value>
        </init-param>

```

# Migration des répertoires des données


```
cp -fr /applications/data/8/data/metadata_data /applications/tomcat/mongeosource-data/data_8/data/metadata_data
```

* copier les thésaurus
* copier les logos




# Ajouter un noeud

## Création avec le script

Un script de création permet l'ajout de la configuration pour chacun des noeuds :

```
cd geosource/WEB-INF/node-utils
./node-mgr.sh admin_1044 xyz 1044 jdbc:postgresql://192.168.6.130:1521/db_1044_2014 postgres 2
sed -i s/j2e://g ../web.xml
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



# Ajouter un compte de test

```

INSERT INTO Users (id, username, password, name, surname, profile, kind, organisation, security, authtype) VALUES  (111,'admin','46e44386069f7cf0d4f2a420b9a2383a612f316e2024b0fe84052b0b96c479a23e8a0be8b90fb8c2','admin','admin',0,'','','','');
INSERT INTO Address (id, address, city, country, state, zip) VALUES  (111, '', '', '', '', '');
INSERT INTO UserAddress (userid, addressid) VALUES  (111, 111);
```

