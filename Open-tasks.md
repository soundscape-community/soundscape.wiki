What do we need to do to make this usable again?

## Milestones
- [x] get app to compile and run in simulator
- [x] stand up minimal OpenStreetMap data source
- [x] get app to compile and run on device without iOS developer account
  - [x] disable iCloud key/value storage
  - [x] disable push notifications
- [x] restore search functionality
- [ ] Github Action to automatically build/text
- [ ] establish permanent tile data source
- [ ] establish permanent search service
- [ ] build and submit to app store

## App changes
- [x] restore search functionality -- see [issue #2](https://github.com/openscape-community/openscape/issues/2)
- [ ] replace or remove missing URLs
  - [ ] tile server
  - [ ] search server
  - [ ] privacy policy
  - [ ] terms of use
  - [x] blog (removed)
  - [x] Recreation Activities menu item (removed)
  - [ ] telemetry
  - [ ] feedback email address
  - [ ] app store ID for "Rate" link
- [ ] rebrand app
  - [x] find/replace "AppName" -> Openscape
  - [x] find/replace "CompanyName" -> Openscape Community
  - [ ] replace remaining instances of Soundscape

## Back-end changes
- [x] need at least one of the following:
  - [x] fix imposm + Python-based ingestion service code (svcs/data)
    - [x] missing file: kubescape.py
    - [x] fix Dockerfiles
    - [x] docker-compose for PostGIS + ingest + tile services
  - [ ] fix osm2pgsql + Rust-based ingestion service code (svcs/data/misc)
    - [x] fix Dockerfile
    - [ ] docker-compose for PostGIS + ingest + tile services
  - [x] create alternative back-end(s) with lower storage and/or compute footprint?
    - [x] server that translates queries and forwards to Overpass server -- see [Overscape](https://github.com/openscape-community/overscape-server)
    - [ ] offline setup: downloadable map data bundles
    - [ ] static hosting of JSON tiles -- see [issue #8](https://github.com/openscape-community/openscape/issues/8)
- [ ] permanent hosting
  - [ ] Azure setup?
  - [ ] physical hardware?

## Authoring tool
- [ ] any interest in preserving this?