This page explains the source code-level changes that were necessary to add NaviLens-related functionality to Soundscape. The goal is both to describe the implementation and also serve as a guide for future developers looking to make comparable changes.

## Back-end

NaviLens-enabled locations are not generally tagged in OpenStreetMap. However, provided with a set of latitudes/longitudes where NaviLens codes exist, we can store and serve data points that the app can treat like normal OSM features. In the GeoJSON served by the tile server, these synthetic data points are marked with `"qr_code:navilens": "yes"` in their properties.

### Support for non-OSM data
See PR [#135](https://github.com/soundscape-community/soundscape/pull/135)

1. Add a `non_osm_data` table to the database.
2. Add a clause to the SQL `soundscape_tile` function to include rows from `non_osm_data` in addition to the OSM data in the served map tiles.
3. Add an `--extradatadir` argument to `ingest.py`, which specifies an optional directory containing CSV files to be loaded into the `non_osm_data` table during database provisioning.
    1. Each CSV must have at least four columns: `latitude`, `longitude`, `feature_type`, and `feature_value`. All other columns will be saved/served as key/value pairs in the item's properties.
    2. Each row is assigned a large positive value for `osm_id` to ensure it does not conflict with any real OSM objects.

### Infrastructure to load non-OSM data on demand
1. Add an `ingest_non_osm.py` script that ingests the non-OSM data on demand. This same code is also called by `ingest.py` during scheduled OSM ingestion. See commit b497a07.
2. Update `docker-compose.yml` to mount `non_osm_data` as a volume on the ingest container. This avoids bloating the container with a copy of the data , and also allows the data to be updated without rebuilding the image.

## Front-end

NaviLens features received from the backend will be classified as a new `SuperCategory` type `navilens`. This facilitates associating a different sound effect type with callouts for NaviLens-enabled locations. It also allows us to display different buttons on location detail or destination card views, notably offering to launch the NaviLens app.

### Add action to launch NaviLens from location detail view
See PR [#144](https://github.com/soundscape-community/soundscape/pull/144)

Also required adding 'navilens' URL scheme to info.plist. See commit [90d0d65](https://github.com/soundscape-community/soundscape/commit/90d0d6534f5c11ec2b19f8e886560fa2a4f6bfe3)

### Announce NaviLens availability in spoken callouts
See PR [#166](https://github.com/soundscape-community/soundscape/pull/166)

### Add NaviLens button to app home screen when in range
See PR [#174](https://github.com/soundscape-community/soundscape/pull/174)

Implemented a `NavilensRecommender` class to render a button on the home screen to launch NaviLens when the user is within 30m of any NaviLens-tagged POI. Subsequent PR #179 changed this behavior to set a beacon instead of launching NaviLens if the destination is further away than the current GPS accuracy.

### Add NaviLens Codes as Nearby Places filter
See PR [#179](https://github.com/soundscape-community/soundscape/pull/179)

### Enter sleep mode before launching NaviLens
See commit [8812232](https://github.com/soundscape-community/soundscape/commit/881223203092511620929839b52efa033866daba)