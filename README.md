# GIST 604B – OSM & PostGIS

Repository for working with OSM spatial data using PostgreSQL and PostGIS.

**Student:** Rianna Deckowitz
**Course:** GIST 604B – Open Source GIS
**Module:** M5: OSM & PostGIS Spatial Analysis
**University of Arizona**

## Project Description
Practiced applying SQL queries to OSM data using Arizona as an example. Applied a similar workflow to Colorado with unique queries. These tasks included both analyzing and visualizing data. 

## Tools and Technologies
- PostGIS
- OSM
- Jupyter Notebooks

## What I Did
- open PostgreSQL database with PostGIS enabled using the docker function
- download and load OSM shapefiles for analysis
- run queries on the state of Arizona's data to determine restaurant distribution, park area by county, restaurants near a street, railway density, and amenity synthesis
- author queries for the state of Colorado following a similar workflow which determine the location of schools in the state, the food establishments per area, and the schools near a park

## How to View / Run
Run  by adding to a codespace

## Repository Structure

    .
    ├── .devcontainer/
    │   ├── Dockerfile
    │   └── devcontainer.json
    ├── notebooks/
    │   ├── setup_osm_postgis.ipynb
    │   └── osm_postgis_queries.ipynb
    ├── sql/
    │   └── arizona/
    │       ├── 01_osm_restaurant_distribution.sql
    │       ├── 02_osm_park_area_by_county.sql
    │       ├── 03_osm_restaurants_near_streets.sql
    │       ├── 04_osm_railway_density_by_county.sql
    │       └── 05_osm_county_amenity_synthesis.sql
    ├── src/
    │   └── setup_osm_postgis.py
    ├── docker-compose.yml
    ├── pyproject.toml
    ├── uv.lock
    └── README.md

## Notes

- Notebooks are for exploration and learning.
- sql/arizona folder contains sql scripts discussed in the lectures.
- Data is downloaded and prepared inside the Codespace environment and is not stored in this repository.
- The database runs in a separate PostGIS container using Docker.
