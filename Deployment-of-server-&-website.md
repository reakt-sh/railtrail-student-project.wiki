# Deployment for Development

This describes a local, lightweight deployment for developing the RailTrail

## Prerequisites

- NodeJS version 18.16.0
- python3
- docker-compose

## Database

~~~
cd Railtrail/Server
docker-compose -f docker-compose-dev.yml build
docker-compose -f docker-compose-dev.yml up
~~~

## Express-Backend-Server

### Get environment variables 

Rename `.env.example` to `.env`

### Start server

~~~
cd Railtrail/Server
npm i
npm run prisma
npm run build
npm run start
~~~

### Start development (auto reloading) server

~~~
cd Railtrail/Server
npm i
npm run prisma                # ensure that the database is reachable
npm run dev
~~~

## Frontend

### Get environment variables 

Rename `.env.development` to `.env`

### Start server

~~~
cd Railtrail/Website
npm i
npm run build
npm run start
~~~

### Start development server

Keep `.env.development` file as is, DO NOT rename it. Then run:

~~~
cd Railtrail/Website
npm i
npm run dev
~~~

Page loads may be slow as pages are rendered on demand. 

## Vehicle simulator

~~~
export BACKEND_URI=http://localhost:8080/api/tracker/oyster/lorawan
cd Railtrail/vehicle-simulator
python src/main.py
~~~

## Manual Database Initialization

All these assume that the backend and the frontend are running using their default ports.

### create a user

Navigate to `http://localhost:3000/signup`, and enter a new username and password. You will be logged in as said user, if the url changes to `http://localhost:3000/signup?success=true`.

If you already have created a user, navigate to `http://localhost:3000/login`, and enter the users credentials.

### add a tracker

Add the tracker that is simulated by the vehicle simulator. Navigate to `http://localhost:3000/management/trackers`, and enter the tracker name `vehicle-simulator`. As there is no vehicle yet, leave that field empty. Click on "Hinzufügen" to add the tracker.

### add a vehicle type.

There needs to be at least one vehicle type. Navigate to `http://localhost:3000/management/vehicleTypes`, leave the selection on "[Neue Fahrzeugart hinzufügen]", and enter a unique name and value for the icon. That value currently does nothing. Click on "Hinzufügen" to add the vehicle type.

### add a track

Navigate to `http://localhost:3000/management/add_track`, enter the name of both start and end of the track, then select the file containing the GeoJSON `FeatureCollection<Point>`, serialized as JSON. Click on "Absenden" to add the track.

### add a vehicle that tracks the vehicle simulator

Navigate to `http://localhost:3000/management/vehicles`. There leave the selection on "[Neues Fahrzeughinzufügen]", and enter a name for the vehicle. Select the track, vehicle type, and tracker you have prevoiusly added.

### (optional) add some poi types and POIs

To add some point of interests or types of points of interest, navigate to `http://localhost:3000/management/poi` or `http://localhost:3000/management/poiTypes`, respectively.

### Verify your success

The vehicle simulator should now show up as an icon on the map at `http://localhost:3000/map`, or as a list entry in `http://localhost:3000/list`.

Points of Interest should also show up on the map at `http://localhost:3000/map`.

## Manual Database Inspection

This section explains how to inspect the database bypassing the backend. Doing this might be useful to triage problems.

Assuming that the database is running in a docker container named `server-postgres-1`, execute 

~~~sh
docker exec -ti server-postgres-1 bash 
~~~

to obtain a shell inside of the database docker container. In there run

~~~sh
psql -d railtrail
~~~

for an interactive SQL shell.

Some useful commands might be:

~~~SQL
SELECT COUNT(1) from "Log";                                              --- get the number of tracker logs in the database

SELECT * from "User";                                                    --- Look up names of registered users

SELECT "uid", "name", "isTurningPoint", "typeId", "trackId" from "POI";  --- Get a compact list of known POIs
~~~

# Deployment to production

For the most basic deployment, simply run `docker compose up` in the `/Server` directory. However this deployment will have some flaws like missing TLS support, that are best solved with a reverse proxy.

Always remeber to change the password of the automatically created initial user.

## TODO: Setting up a reverse proxy 
