# PostGIS Database Orchestration

**Student:** Dez Kennedy  
**Course:** GIST 604B – Open Source GIS  
**Module:** Module 4 – PostGIS Database Orchestration  
**University of Arizona**  

# Project Description
Repository for working with spatial data using PostgreSQL and PostGIS. This project used to setup a PostGIS environment and import shapefiles as spatial datasets. This project uses SQL queries to answer questions using the New York City database in a POstGIS environment.

# Tools & Technologies
- PostGIS
- PostgreSQL 19
- Docker Compose 

# What I did
- Set up a PostGIS-enabled PostgreSQL database using Docker
- Imported spatial datasets into a database environment
- Wrote SQL queries to analyze spatial data
- Performed geometry operations and spatial relationships
- Executed spatial joins and multi-table spatial analysis
  
## How to View / Run

- Execute queries directly in the `sql/` files using the VS Code PostgreSQL extension.
- Data is downloaded and prepared inside the Codespace environment and is not stored in this repository.
- The database runs in a separate PostGIS container using Docker.

## Repository Structure

    .
    ├── README.md
    ├── .devcontainer
    │   ├── devcontainer.json
    │   └── Dockerfile
    ├── sql/
    │   ├── 01_basic_sql_queries.sql
    │   ├── 02_geometry_queries.sql
    │   ├── 03_spatial_relationships.sql
    │   └── 04_spatial_joins.sql
    ├── demos/
    │   ├── demo_aggregation_queries.sql
    │   ├── demo_basic_queries.sql
    │   ├── demo_filtering_queries.sql
    │   └── demo_postgis_queries.sql
    └── docker-compose.yml

