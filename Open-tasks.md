What do we need to do to make this usable again?

## Milestones
- [x] get app to compile and run in simulator
- [x] stand up minimal OpenStreetMap data source
- [x] get app to compile and run on device without iOS developer account
  - [x] disable iCloud key/value storage
  - [x] disable push notifications
- [ ] restore critical missing functionality
  - [ ] search
  - [ ] others?
- [ ] establish permanent OpenStreetMap data source
- [ ] build and submit to app store

## App changes
- [ ] restore search functionality
- [ ] replace or remove missing URLs
  - [ ] backend server -- turn into a configurable setting?
  - [ ] privacy policy
  - [ ] terms of use
  - [ ] blog
  - [ ] telemetry
  - [ ] feedback
  - [ ] others?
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
  - [x] create alternative back-end(s) with lower storage footprint?
    - [x] server that translates queries and forwards to Overpass server -- see [Overscape](https://github.com/openscape-community/overscape-server)
    - [ ] offline setup: downloadable map data bundles
- [ ] permanent hosting
  - [ ] Azure setup?
  - [ ] physical hardware?

## Authoring tool
- [ ] any interest in preserving this?