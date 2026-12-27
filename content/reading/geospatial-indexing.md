---
title: "Geospatial indexing: geohash, S2, H3 and R-trees"
date: 2026-12-27
summary: How databases and services answer "what's near here?" fast. Covers why latitude and longitude don't fit ordinary indexes, distances on a sphere, space-filling curves (Z-order and Hilbert), geohash and how Redis GEO stores 52-bit geohashes in a sorted set, Google's S2 (cube faces, 31 levels, cell ID ranges, region coverings), Uber's H3 (hexagons, aperture 7, pentagons, k-rings), R-trees and PostGIS (GiST, ST_DWithin, index-assisted KNN), quadtrees for moving objects, designing a nearby-drivers service, hot spots and sharding by cell, and how to choose.
tags: databases, distributed systems
daily: true
---

"Show restaurants within 2 km," "find the nearest five drivers," "which delivery zone is this address in?" Location queries are everywhere, and they don't fit the tools most backends are built on. A B-tree indexes one dimension: it can find all rows with `lat` between two values, or all rows with `lng` between two values, but not points inside a circle without scanning a wide strip of the planet. The solutions all do one of two things. Either they **map two dimensions onto one** with a space-filling curve, so that nearby points usually get nearby keys and an ordinary index works (geohash, Google's S2, Uber's H3), or they build a **tree of bounding boxes** that indexes shapes directly (R-trees, as in PostGIS). This reading explains both families, shows how Redis, PostgreSQL, MongoDB and Uber use them, and walks through designing a "nearby drivers" service.

## 1. Why location is awkward

Three things make geospatial data different from ordinary columns.

**Two dimensions, one index.** A composite index on `(lat, lng)` helps only with the first column's range. A query for a 2 km circle at 52°N becomes "latitude between 51.98 and 52.02" (a band around the whole planet) and then a filter on longitude. In a dense city, that band contains a huge number of points that are nowhere near you.

**The Earth is round.** Degrees of longitude shrink towards the poles: one degree is about 111 km at the equator and about 0 at the poles. A "box" of ±0.02 degrees is a different shape in Oslo than in Singapore. Distances need spherical formulas such as the haversine formula (accurate to about 0.5% on a sphere, since the Earth is slightly flattened) or ellipsoidal ones such as Vincenty or Karney's algorithms when precision matters. And the 180th meridian and the poles break naive "min/max longitude" logic.

**Shapes, not just points.** Delivery zones, city boundaries, flood plains and routes are polygons and lines. "Which zone contains this point?" and "which roads intersect this area?" are as common as "what's near me?"

The common strategy is the same in every system: **use a cheap, approximate index to find candidates, then run an exact geometric test on the candidates.** The index answers "which cells or boxes could contain matches"; the exact test (haversine distance, point-in-polygon) removes false positives. Everything below is a different way to make the first step cheap and the false positive rate low.

## 2. Space-filling curves: from 2D to 1D

A **space-filling curve** visits every cell of a grid exactly once, giving each cell a position number. If you store each point under the number of the cell it falls in, a 1D index on that number becomes a crude 2D index: a region of space corresponds to a few ranges of numbers.

<!--diagram:geo-grids-1227-->

The two curves that matter:

- **Z-order (Morton order).** Interleave the bits of the x and y coordinates: x₁y₁x₀y₀... The curve zigzags in a "Z" pattern at every scale. It's trivial to compute and has a nice property: a key's prefix identifies a containing square. Its weakness is the jumps: cells that share an edge can be far apart on the curve (in the diagram, cells 3 and 9). A query near such a boundary must look at several separate ranges.
- **Hilbert curve.** A more intricate recursive path in which **consecutive positions are always adjacent cells**. It has better locality than Z-order: a compact region maps to fewer, longer ranges. The price is slightly more complex computation.

Both are hierarchical: each cell splits into four children whose keys extend the parent's key, so a parent cell's descendants occupy one contiguous key range. That's what lets a B-tree or sorted set answer "everything inside this cell" with a single range scan.

## 3. Geohash

**Geohash** (Gustavo Niemeyer, 2008) is Z-order on latitude and longitude, written in base32. Each character adds 5 bits, alternating between longitude and latitude, so each extra character makes the cell about 32 times smaller. A 5-character geohash is a cell a few kilometres across; 9 characters is a few metres. Two properties made it popular:

- **Prefix = containment.** `u4pruyd` is inside `u4pru`, so `WHERE geohash LIKE 'u4pru%'` finds everything in that cell with an ordinary string index.
- **Easy to store anywhere.** It's just a string or integer, so any key-value store, search engine or SQL database can index it.

The weaknesses come from Z-order and from using raw latitude and longitude:

- **Edge effects.** Two points a metre apart on opposite sides of a cell boundary can have completely different prefixes. Every radius query must therefore search the cell containing the centre **plus its eight neighbours** (or more, if the radius is larger than a cell), then filter by exact distance.
- **Distortion.** Cells are rectangles in degrees, so they get narrower towards the poles and are never square in metres.

**Redis GEO** is a clean example of geohash done well. The documentation for `GEOADD` explains that a geo index "is just a sorted set": latitude and longitude bits are interleaved into a **52-bit integer**, which fits exactly in the double-precision score of a sorted set without losing precision. A radius or box query works by "checking the 1+8 areas needed to cover the whole shape and discarding elements outside it": for each area, Redis drops low-order bits to get a score range and does a range scan. Distances use the haversine formula on a sphere, and the docs warn the error can be up to 0.5% in the worst case. Latitudes are limited to about ±85.05° (the Web Mercator limit), so areas very near the poles aren't indexable, and coordinates are given longitude first. Adding a point is O(log N), and since it's a sorted set, you remove points with `ZREM`.

Elasticsearch and OpenSearch also support geohash-based aggregations (along with their own BKD-tree point indexes), and many hand-rolled systems in DynamoDB or Cassandra use a geohash prefix as a partition key.

## 4. Google's S2

Google's **S2** library takes the space-filling-curve idea and fixes the distortion problem. Instead of gridding latitude and longitude, it:

1. Projects the sphere onto the **six faces of a cube**, with a transform that keeps cells closer to equal area than a naive projection.
2. Recursively splits each face into four children, from **level 0** (a whole face) to **level 30**, where leaf cells are about **1 cm** across.
3. Orders cells along a **Hilbert curve** on each face, joined into one continuous loop around the cube.
4. Encodes each cell as a **64-bit ID**: 3 bits for the face, 2 bits per level for the child choice, and a trailing marker bit whose position gives the level.

The S2 documentation highlights the key property: a cell's descendants form a **contiguous range of IDs** (`range_min` to `range_max`), so containment is a range check and "all points in this cell" is a range scan. Because it's a Hilbert curve, nearby cell IDs usually correspond to nearby cells, though not always the reverse.

The other half of S2 is the **region coverer**. To query a circle or polygon, you ask S2 for a small set of cells, possibly at different levels, that covers the region:

- `GetCovering` returns cells covering the whole region (a superset: no false negatives, some false positives).
- `GetInteriorCovering` returns cells entirely inside it (a subset: useful to skip exact tests for points well inside).
- `max_cells` (default 8) trades accuracy for the number of ranges to scan; `min_level` and `max_level` bound the cell sizes. Long, thin shapes need more cells.

A query then becomes: compute the covering (say, 8 to 20 cells), turn each into an ID range, scan those ranges in any sorted index, and filter candidates exactly. Because cells vary in size, a covering hugs the shape much better than a fixed 3×3 grid of geohash cells.

S2 underpins geospatial features in many systems: Google's own products, MongoDB's `2dsphere` index, CockroachDB's spatial indexes, Foursquare and others. Its downsides are complexity (cube projection, variable-level coverings) and that cells are squares, so neighbours at edges and corners are at different distances.

## 5. Uber's H3

Uber's **H3**, open-sourced in 2018, solves a different problem. Uber needed to **aggregate** events (ride requests, trips, orders) into areas for surge pricing, dispatch and analysis, and to reason about neighbouring areas. Isaac Brodsky's announcement explains the choice of hexagons: a hexagon has "only one distance between a hexagon centerpoint and its neighbors'," while squares have two (edge and corner neighbours) and triangles three. When people and cars move continuously across a city, hexagons minimise the distortion of bucketing them, and smoothing or diffusing values to neighbours needs only one set of weights.

How H3 is built:

- The grid is laid on the faces of an **icosahedron** (a 20-sided solid) using gnomonic projections, giving **122 base cells**.
- There are **16 resolutions** (0 to 15). Each finer resolution has cells with about **one seventh** the area of the parent ("aperture 7"), so seven children roughly cover a parent, though not exactly: unlike S2, H3's hierarchy isn't perfectly nested, because hexagons can't be split into smaller hexagons.
- An icosahedron can't be tiled with hexagons alone, so there are **12 pentagons** at every resolution, one at each vertex. Uber oriented the icosahedron so the vertices fall in the ocean, which "helps avoid pentagons surfacing" in practice.
- Each cell is a **64-bit integer**.

The operations that make H3 useful:

- **Point to cell** at a chosen resolution, and back to a centre or boundary.
- **k-ring** (now called `gridDisk`): all cells within grid distance k, a good approximation of a circle. Ring 1 is the centre plus its six neighbours.
- **Compact/uncompact:** represent a region with a mix of resolutions. Uber's post gives an example of 10,633 resolution-6 hexagons compacting to 901 cells.
- **Directed edges** between neighbouring cells, useful for modelling movement.

H3 shines for **aggregation and analytics**: group events by cell at resolution 7 or 8, compute supply and demand per cell, smooth with k-rings, join datasets on cell IDs. It's widely used in data warehouses (BigQuery, Snowflake, Databricks and others have H3 functions) and in pricing and logistics. For exact "within 2 km" queries, it works as a candidate filter like the others.

## 6. R-trees and PostGIS

The other family doesn't map to 1D at all. An **R-tree** (Guttman, 1984) is a balanced tree where each node stores the **minimum bounding rectangle** of everything beneath it. To find shapes intersecting a query box, you descend only into children whose rectangles intersect it. Points, lines and polygons are all indexed by their bounding boxes, and the exact geometry test happens on the candidates.

R-trees handle what curves handle badly: polygons of very different sizes, and queries like "which zones contain this point?" or "which parcels intersect this road?". Their weaknesses are that bounding boxes can overlap (so a search may descend several branches), and that heavy update workloads degrade the tree's quality over time.

**PostGIS** implements R-tree-style indexing through PostgreSQL's **GiST** framework (`CREATE INDEX ... USING GIST (geom)`). A few practical points:

- **Geometry versus geography.** `geometry` works in a planar coordinate system (fast, but distances are in that system's units); `geography` works on the spheroid with distances in metres. `ST_DWithin` on geography measures on the spheroid by default, or on a sphere if you pass `use_spheroid = false`, which is faster.
- **Use index-aware functions.** `ST_DWithin(a, b, distance)` includes a bounding-box comparison, so the planner can use a spatial index. Writing `ST_Distance(a, b) < 2000` in a `WHERE` clause computes the distance for every row instead.
- **Nearest neighbour with `<->`.** `ORDER BY geom <-> point LIMIT 10` lets PostgreSQL walk the GiST index best-first, reading only the nearest rows. Crunchy Data's Martin Davis showed an example dropping from about 14 seconds (full scan and sort) to about 8 ms with the same result. For "nearest N for each row of another table," a `JOIN LATERAL` with the same `ORDER BY ... LIMIT` runs the index search per row.
- **SP-GiST and BRIN** are alternatives: SP-GiST supports quadtree and k-d tree partitioning (good for points), and BRIN is tiny and good for huge, spatially clustered, append-only tables.

Search engines use related structures: Lucene (Elasticsearch, OpenSearch, Solr) indexes points with **BKD trees**, a block-based k-d tree variant, and shapes with a triangle-based tessellation.

## 7. Quadtrees and moving objects

A **quadtree** recursively splits space into four quadrants, but only where needed: a cell splits when it holds too many points. Dense downtown areas get small cells; empty countryside stays as big cells. That adaptivity makes quadtrees a good in-memory structure for **moving objects** such as drivers, couriers and scooters, where data changes constantly and lives in RAM.

The classic design for a nearby-drivers service keeps driver positions in memory, indexed by cell (quadtree, geohash, S2 or H3 cell), and updates them every few seconds as drivers report locations. Each update removes the driver from the old cell if it moved and inserts it into the new one. Queries look up the cells covering the search area and filter by exact distance. Fixed grids (geohash, S2 or H3 at one resolution) are simpler to shard and update than adaptive trees; quadtrees use memory more evenly. Many real systems combine them: a fixed grid for sharding and a finer structure within each shard.

## 8. Designing "nearby drivers"

Putting the pieces together for a ride-hailing or delivery service:

**Ingest.** Each driver app sends a location every few seconds (say 4). With 1 million online drivers that's 250,000 updates per second. The updates go to a stateless ingest tier, then to the location service. Locations are ephemeral, so the hot store is in memory (Redis GEO, or a custom in-memory index); a stream (Kafka) carries updates to analytics and history storage.

**Index.** Choose a cell scheme and resolution so that a typical query covers a handful of cells. With H3, resolution 8 cells are under a square kilometre on average, and a k-ring of 1 or 2 covers a reasonable pickup radius. With S2, level 12 or 13 cells are a similar size; with geohash, about 6 characters.

**Shard by cell.** Partition the in-memory index by a coarse cell (for example, H3 resolution 4 or 5, or a city-level region), so a query touches one or a few shards. This keeps related data together and makes each shard's index small.

**Query.** For "drivers within 2 km of this rider": compute covering cells (k-ring or S2 covering), fetch candidates from each, compute exact distances, filter, and rank, often by **estimated time of arrival** along roads rather than straight-line distance, since a driver across a river is far away in practice. The geospatial index produces candidates; a routing engine makes the final choice.

**Handle hot spots.** A stadium after a concert or an airport at rush hour concentrates riders and drivers in a few cells. Fixed sharding by coarse cell can overload one shard. Mitigations include finer sharding in known hot areas, replicas for reads, and splitting a hot cell across several shards (one reason adaptive structures and variable-level S2 coverings appeal).

**Staleness and consistency.** A location is a few seconds old by the time it's queried, and a driver may have accepted another trip. Treat the index as a candidate generator and confirm availability with a strongly consistent dispatch step (a compare-and-set on the driver's state) before assigning.

**Privacy.** Location data is sensitive personal data. Keep precise positions only as long as needed, coarsen them for analytics (H3 at a lower resolution is a convenient way to do that), and control access tightly.

## 9. Choosing an approach

| Need | Good fit |
|---|---|
| Points, radius and nearest-neighbour queries, simple ops | Redis GEO (geohash in a sorted set), or a geohash or S2 column in your existing database |
| Rich shapes, polygons, joins with business data | PostGIS with GiST indexes; MongoDB `2dsphere`; CockroachDB spatial |
| Aggregation, analytics, pricing zones, smoothing between neighbours | H3 cells as join keys and grouping keys |
| Accurate coverings at global scale, mixed cell sizes | S2 cells and region coverings |
| Rapidly moving objects in memory | Fixed grid (geohash, S2 or H3) sharded by coarse cell, optionally quadtrees inside shards |
| Full-text plus geo filtering | Elasticsearch or OpenSearch (BKD trees, geo_shape) |

A few rules hold whatever you choose:

- **Always filter candidates exactly.** Cells and bounding boxes are approximations.
- **Pick resolution from query size.** Too-small cells mean many ranges per query; too-large cells mean many false positives. Aim for a query to touch roughly 4 to 20 cells.
- **Be explicit about coordinate order and systems.** Redis and GeoJSON use longitude first; many APIs use latitude first. Swapped coordinates put your users in the ocean (or Antarctica).
- **Watch the edges of the map.** Test near the 180th meridian, near the poles if relevant, and across cell boundaries.
- **Don't confuse straight-line distance with travel distance.** For anything involving vehicles or people, the final ranking should come from a routing engine.

## Key takeaways

- B-trees index one dimension. Geospatial systems either map 2D to 1D with space-filling curves (geohash, S2, H3) or index bounding boxes directly (R-trees).
- Every approach uses a cheap approximate index for candidates and an exact geometric test to filter.
- Z-order (geohash) is simple and prefix-friendly but has edge jumps, so radius queries check a cell plus 8 neighbours. Redis GEO stores 52-bit interleaved geohashes as sorted-set scores, with haversine distances accurate to about 0.5%.
- S2 projects onto a cube, uses Hilbert curves, levels 0 to 30 (leaf cells about 1 cm) and 64-bit IDs where a cell's descendants form one ID range; region coverings approximate shapes with a few mixed-size cells.
- H3 uses hexagons on an icosahedron: 16 resolutions, each 1/7 the area, 12 pentagons, 64-bit IDs. Equal-distance neighbours make it ideal for aggregation and smoothing.
- PostGIS uses GiST (R-tree-style) indexes; use `ST_DWithin` for distance filters and `ORDER BY <-> LIMIT` for index-assisted nearest neighbours.
- A nearby-drivers service is an in-memory cell index sharded by coarse cell, with exact filtering, ETA-based ranking, hot-spot handling and a consistent dispatch step.

## Discussion questions

1. Where in your product does a query ask "what's near here?" or "which area contains this?", and how is it implemented today? Would it survive 10x more data?
2. A radius query uses geohash cells but misses results near cell boundaries. What's the likely bug, and how would you fix it?
3. When would you choose H3 hexagons over S2 squares, and vice versa? Think about aggregation, exact coverage and nesting.
4. A stadium empties and one cell suddenly holds 50,000 riders and 2,000 drivers. What happens to your sharding and query latency, and what would you change?
5. How long should you keep precise location history, and at what resolution should analytics see it? What would a privacy review ask you?

## Sources

- Isaac Brodsky, "H3: Uber's Hexagonal Hierarchical Spatial Index", Uber Engineering, June 2018. https://www.uber.com/blog/h3/
- S2 Geometry, "S2Cell Hierarchy" developer guide (cube projection, levels, Hilbert ordering, cell IDs, region coverer). https://s2geometry.io/devguide/s2cell_hierarchy
- Redis documentation, `GEOADD` and `GEOSEARCH` (sorted-set storage, 52-bit geohash, 1+8 area search, haversine error, latitude limits). https://redis.io/docs/latest/commands/geoadd/
- PostGIS documentation, `ST_DWithin`. https://postgis.net/docs/ST_DWithin.html
- Martin Davis, "A Deep Dive into PostGIS Nearest Neighbor Search", Crunchy Data, April 2020. https://www.crunchydata.com/blog/a-deep-dive-into-postgis-nearest-neighbor-search
- Antonin Guttman, "R-Trees: A Dynamic Index Structure for Spatial Searching", SIGMOD 1984.
- Gustavo Niemeyer, geohash (2008); MongoDB documentation on `2dsphere` indexes; CockroachDB spatial indexing documentation; Lucene BKD tree documentation.
- H3 documentation (h3geo.org) for current API names such as `gridDisk`.
- Earlier readings on this site: database indexing, consistent hashing and partitioning, Redis internals, vector search, caching at scale.

*Verification note: H3's design rationale, structure (16 resolutions, aperture 7, 122 base cells, 12 pentagons, 64-bit IDs) and compaction example; S2's cube projection, levels, leaf size, ID layout, range containment and coverer defaults; Redis GEO's storage, search method, error bound and limits; ST_DWithin's units and index behaviour; and the PostGIS KNN example timings were checked against the cited pages today. Geohash's origin and character sizes, haversine and ellipsoidal formulas, R-tree and quadtree descriptions, MongoDB/CockroachDB use of S2, Lucene BKD trees, H3's newer function names and approximate cell sizes per resolution, and the nearby-drivers design numbers are from memory or illustrative rather than re-checked today.*
