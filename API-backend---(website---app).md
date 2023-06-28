# Introduction
The syntax for the Requestbody and Responsebody will be a mixture of Typescript and JSON. That means a valid example for {hello?: string} would be {hello: "hello"} and also {}
## Login
### POST /api/login/website
**Requestbody:** 
~~~typescript
{
    username: string; // The username that was entered into the login-form
    password: string; // The password that was entered into the login-form
}
~~~
**Responsebody:** 
~~~typescript
{
    token: string;    // A jwt session token
}
~~~ 
if login with the user data was successful

On error: 401

### POST /api/login/signup
**Description:** Currently a workaround to get a token while DB is not running. This will be deleted later.

**Requestbody:** 
~~~typescript
{
    username: string, 
    password: string
}
~~~
**Responsebody:** 
~~~typescript
{
    token: string
}
~~~
if username is "liam"

On error: 400

## Init
### GET /api/init/app/track/:trackId
**Description:** Init data for a specific track. 

**Responsebody:** 
~~~typescript
{
    trackId: number; // Positive integer to uniquely identify track
    trackName: string; // E.g. "Malente-Lütjenburg"
    trackPath?: GeoJSON.GeoJSON;
    trackLength: number, // Total length of the track in meters
    pointsOfInterest: PointOfInterest[];
}
~~~
with PointOfInterest
~~~ typescript
{
    type: POIType;
    name?: string;
    pos: Position; // A gps position of the poi
    percentagePosition: number;  // A position mapped onto percentage 0-100) e.g. 0% Malente; 100% Lütjenburg
    isTurningPoint: boolean; // Can a vehicle be turned at this poi?
}

~~~
and POIType
~~~typescript
{
    None,
    LevelCrossing,
    LesserLevelCrossing,
    Picnic,
    TrackEnd,
}
~~~

### GET /api/init/app/tracks
**Description:** List of tracks

**Responsebody:** 
~~~typescript
[
{
    id: number,
    name: string // human readable name
},...
]
~~~
### PUT /api/init/app
**Description:** Get track inforamtion for specific position

**Requestbody:**
~~~typescript
{
    pos: Position
}
~~~
with Position
~~~typescript
{
    lat: number
    lng: number
}
~~~
**Responsebody:** 
~~~typescript
{
    trackId: number; // Positive integer to uniquely identify track
    trackName: string; // E.g. "Malente-Lütjenburg"
    trackPath?: GeoJSON.GeoJSON;
    trackLength: number, // Total length of the track in meters
    pointsOfInterest: PointOfInterest[];
}
~~~
and PointOfInterest
~~~typescript
{
    type: POIType;
    name?: string;
    pos: Position; // A gps position of the poi
    percentagePosition: number;  // A position mapped onto percentage 0-100) e.g. 0% Malente; 100% Lütjenburg
    isTurningPoint: boolean; // Can a vehicle be turned at this poi?
}
~~~

### GET /api/init/website

**Description:** List of tracks

**Responsebody:** 
~~~typescript
[
{
    id: number,
    name: string // human readable name
},...
]
~~~

### GET /api/init/website/:trackId

**Description:** Get information for specific track.

**Responsebody:** 
~~~typescript
{
    trackPath: GeoJSON.GeoJSON;   // A geojson containing the tracks points.
    pointsOfInterest: PointOfInterest[];
}
~~~

## Vehicles
### GET /api/vehicles/app/getId/:trackId
**Description**: Get database uid for the app

**Requestbody:**
~~~typescript
{
    vehicleName: string
}
~~~

**Responsebody:**

~~~typescript
{
    vehicleId: number
}
~~~

### GET /api/vehicles/app/:trackId
**Description:** List the vehicles with their position on the track

**Responsebody:**
~~~typescript
[
{
    id: number; // A vehicle id 
    pos: Position; // The last known position
    percentagePosition: number // A position mapped onto percentage 0-100) e.g. 0% Malente; 100% Lütjenburg
    headingTowardsUser: boolean; // Is the other vehicle heading towards the user?
}
,...
]
~~~

### PUT /api/vehicles/app/internalposition
**Description:** Shares position of app with the server and requests information about close vehicles.

**Requestbody:**
~~~typescript
{
    vehicleId: number; // vehicle id of user
    pos: Position; // the current position of user
}
~~~
**Responsebody:**
~~~typescript
{
    vehiclesNearUser: Vehicle[]; // Vehicles that should be marked on the map
    percentagePositionOnTrack: number; // Percentage (0-100) e.g. 0% Malente; 100% Lütjenburg
    passingPosition?: Position; // Only set if needed, this would be a position to stop to wait for other vehicles to pass by
}
~~~

### PUT /api/vehicles/app/externalposition
**Description:** Shares no position of app with the server and requests information about close vehicles and own location

**Requestbody:**
~~~typescript
{
    vehicleId: number; // vehicle id of user
}
~~~
**Responsebody:**
~~~typescript
{
    pos: Position; // The current position as measured by vehicle
    heading: number; // Heading of the vehicle between 0 and 359
    vehiclesNearUser: Vehicle[]; // Vehicles that should be marked on the map
    percentagePositionOnTrack: number; // Percentage (0-100) e.g. 0% Malente; 100% Lütjenburg
    passingPosition?: Position; // Only set if needed
}
~~~

### GET /api/vehicles/website/:trackId

**Description:**
Get information about all vehicles on specific track.

**Responsebody:**
~~~typescript
[
{
    id: number;
    name: string;
    pos: Position;
    heading?: number;     // between 0 and 360
    batteryLevel: number;  // A percentage value between 0% and 100%
},...
]
~~~

## Points of interest

### POST /api/poi/website

**Description:**
Add or update POI.

**Requestbody:**
~~~typescript
 {
    id?: number;                  // Set only if updating poi
    type: POIType;
    name?: string;
    pos: Position;                // The position of the POI
    isTurningPoint: boolean;      // Can the POI be used to turn a vehicle?
}
~~~
**Response:**
An ID or an error.

### DELETE /api/poi/website/:poiId
**Description:**
Delete a specific poi.


## Track upload

### GET /api/trackupload/website

**Description:**
Prepare for uploading a geojson.

**Requestbody:**
~~~typescript
{
    trackName: string;  // E.g. Malente-Lütjenburg
}
~~~

**Response:**
~~~typescript
{
    uploadId: number;   // A unique id for uploading a geojson
}
~~~

### POST /api/trackupload/website/:uploadId

**Description:**
Upload the data.

**Responsebody:**
~~~typescript
 {
    uploadId: number;   
    path: GeoJSON.GeoJSON; // The track as a geojson
}
~~~

## User management for website
This still needs to be implemented but this is a first concept. 

### GET /api/users/website
**Description**:  Used to display a list of all the available users 

**Responsebody:** 
~~~typescript
[
{
    id: number,
    username: string
},...
]
~~~

### POST /api/users/website
**Description:** Used to add a user with a fixed password that later needs to be changed. Only for logged in users.

**Requestbody:**
~~~typescript
{
    username: string,
    password: string
}
~~~


### POST /api/users/website/password
**Description:** Used to change the own password. Only for logged in users.

**Requestbody:**
~~~typescript
{
    oldPassword: string,
    newPassword: string
}
~~~

### DELETE /api/users/website/:userId
**Description:** Used to delete user with `userId`. Only for logged in users.