## Git

###  Checkout source code

`git clone --recursive git@github.com:geosource-catalogue/core-geonetwork.git`

Add a remote to GeoNetwork if you need to fetch updates from GeoNetwork

`git remote add upsteam git@github.com:geonetwork/core-geonetwork.git`

Check your remotes

`git remote -v`

### GéoSource branch

Create a feature branch from master. Check you're in master
`git branch`
`git checkout -b feature/featureOne upstream/master`
The feature could be merged once finished to master.

### Local git repo config

`git config color.status auto`
`git config color.diff auto`

### Submodules

`git submodule update --recursive`

Other link: http://git-scm.com/book/en/Git-Tools-Submodules

To make a change to a submodule, move to the submodule, do the change, push it to github. Then move to project root, add the submodule to the staged area and commit it (the commit will update the submodule to the latest submodule commit). 

## Build GeoSource installer

clean uri catalog web/geosource/WEB-INF/data/config/schemaplugin-uri-catalog.xml if any rewriteURI are in.

`mvn clean install -Penv-geosource`

`cd installer`

`ant`

## Publish installer

GéoSource installers are published on sourceforge: http://sourceforge.net/projects/geonetwork/files/GeoSource%20-%20french%20only/



