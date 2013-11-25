# Migration base de données

* v290/migrate/migrate-db-postgres.sql
* v290/migrate/migrate-default.sql
* v2100/migrate-default.sql
* v2110/1-migrate-db-
* v2110/2-migrate-
* v2110/3-create-tmp-tables-
* v2110/4-copy-to-tmp-
* v2110/5-recreate-old-tables-
* v2110/6-copy-from-tmp-

See https://github.com/geosource-catalogue/core-geonetwork/tree/develop/web/src/main/webapp/WEB-INF/classes/setup/sql-geosource/migrate


TODO: 
* Check settings
Questions:
* Conserver uniquement le français ?



# Configurer l'application

Définir les ressources partagées :

```

<init-param>
    <param-name>geonetwork.dir</param-name>
    <param-value>/applications/nodes-data/data</param-value>
    <!-- Pour chaque noeud, un répertoire /applications/nodes-data/data_<nodeId> sera créé. -->
</init-param>
<init-param>
    <param-name>geonetwork.schema.dir</param-name>
    <param-value>/path/to/multinode/webapp/WEB-INF/data/config/schema_plugins</param-value>
</init-param>
<init-param>
    <param-name>geonetwork.codeList.dir</param-name>
    <param-value>/path/to/multinode/webapp/WEB-INF/data/config/codelist</param-value>
</init-param>
```

# Ajouter un noeud

* web.xml
 * Ajouter le nom du noeud
 * Ajouter le servlet mapping pour le noeud
```
    <servlet-mapping>
        <servlet-name>gn-servlet</servlet-name>
        <url-pattern>/geosource-8/*</url-pattern>
    </servlet-mapping>
```
* Créer config-spring-geonetwork-geosource-8.xml
 * Configurer la base de données
```
<props>
    <prop key="jdbcDataSource.username">www-data</prop>
    <prop key="jdbcDataSource.password">www-data</prop>
    <prop key="jdbcDataSource.Url">jdbc:postgresql://localhost:5432/db_8</prop>
</props>
```



