## Diagram
```mermaid
flowchart TD
    data[OpenStreetMap planet data] -->|".pdf file (~100GB)"| import
    subgraph Container 1
        import(Import server)
    end
    import -->|weekly| import_db[(import)]
    subgraph "PostGIS instance (3TB)"
        import_db
        spare[(spare)]
        active[(active)]
        %% import_db --> spare --> active -->|rotated| import_db
    end
    subgraph Container 2
        tile(Tile server)
    end
    active --> tile
    tile -->|"JSON map tiles<br/>1/20th sq. mi."| aoo[iOS app]
```

## Description
There are three servers running in containers: the import server, the tile server, and a PostGIS instance. The import server fetches OpenStreetMap data for the entire planet (approx. 100GB) on a weekly basis. The import server loads the data into the PostGIS instance.

The PostGIS instance contains three databases, named import, spare, and active. The three databases are rotated, i.e. when the import completes, import becomes active, active becomes spare, and spare is overwritten by the next import. All together, the three databases take up less than 3TB of space.

The tile server responds to queries from the iOS app by querying the active PostGIS database. The queries from the app are for map tiles in JSON format, each corresponding to a 1/20th square mile area. A user session triggers at least tens and potentially hundreds of map tile requests. The tile data responses are cached by the app.

## Commentary
The architecture as described generally captures what Microsoft provided using Kubernetes on Azure.

The bare minimum architecture omits the import server and uses a single database in a PostGIS instance. This provides no means of updating data nor any failover for planned or unplanned downtime.