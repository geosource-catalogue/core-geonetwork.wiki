## Git

###  Checkout source code

`git clone --recursive git@github.com:geosource-catalogue/core-geonetwork.git`

Add a remote to GeoNetwork

`git remote add upsteam git@github.com:geonetwork/core-geonetwork.git`

Check your remote 

`git remote -v`

### GéoSource branch

Create a dev branch
`git checkout -b master`

Create a stable branch
`git checkout -b stable`

### Local git repo config

`git config color.status auto`
`git config color.diff auto`

### Submodules

`git submodule update --recursive`

http://git-scm.com/book/en/Git-Tools-Submodules


## Build

Clean uri catalog web/geosource/WEB-INF/data/config/schemaplugin-uri-catalog.xml
cd installer
ant