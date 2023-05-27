What do we need to do to make this usable again?

## Milestones
- [x] get app to compile and run in simulator
- [x] stand up minimal OpenStreetMap data source
- [x] get app to compile and run on device without iOS developer account
  - [x] remove iCloud key/value storage
  - [x] remove push notifications
- [ ] restore critical missing functionality
  - [ ] search
  - [ ] others?
- [ ] establish permanent OpenStreetMap data source
- [ ] build and submit to app store

## App changes
- [ ] replace missing URLs
  - [ ] privacy policy, terms of use
  - [ ] backend server -- turn into a configurable setting?
- [ ] restore search functionality

## Back-end changes
- [x] fix imposm + Python-based ingestion service code
  - [x] missing file: kubescape.py
  - [x] fix Dockerfiles
  - [x] docker-compose for PostGIS + ingest + tile services
- [ ] fix osm2pgsql + Rust-based ingestion service code
  - [x] fix Dockerfile
  - [ ] docker-compose for PostGIS + ingest + tile services
- [ ] create alternative back-end(s) with lower storage footprint?
  - [x] server that translates queries and forwards to Overpass server -- see [Overscape](https://github.com/openscape-community/overscape-server)
  - [ ] no-server setup: map data bundles for download
- [ ] permanent hosting
  - [ ] Azure setup?
  - [ ] physical hardware?

## Authoring tool
- [ ] any interest in preserving this?