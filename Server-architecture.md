## Diagram
```mermaid
flowchart TD
    data[OpenStreetMap planet data] -->|".pdf file (~100GB)"| import
    subgraph Container 1
        import(Import server)
    end
    import -->|weekly| import_db[(import)]
    subgraph "PostGIS instance (2TB)"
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
There are two servers running in containers, the import server and the tile server. The import server fetches OpenStreetMap data for the entire planet (approx. 100GB) on a weekly basis. The import server loads the data into a PostGIS instance. The instance contains three databases, named import, spare, and active. The three databases are rotated, i.e, when the import completes, import becomes active, active becomes spare, and spare is overwritten by the next import. The tile server responds to queries from the iOS app by querying the active PostGIS database. The queries from the app are for map tiles (1/20th square mile) in JSON format.