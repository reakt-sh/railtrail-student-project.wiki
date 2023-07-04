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

### GET /api/vehicles/website/crudlist/:trackId

**Description:**

Used to get a list of all vehicles that are currently registered at a certain track.

**Responsebody:**

~~~typescript
[
    {
    uid: number, // Uid of the vehicle
    name: string, // String name of the vehicle, perhaps something like "Draisine 1"
    physicalName: string, // The name, that is attached to the vehicle, e.g. "1" for "Draisine 1"
    typeId: number, // The id of the type
    trackerId: string // A unique id to identify the tracker belonging to that vehicle
}
,...
]

~~~

### POST /api/vehicles/website/:trackId

**Description:**

Update or create a vehicle.

**Requestbody:**

~~~typescript
{
    uid?: number, // Null, if creating vehicle, some other value otherwise
    name: string, // String name of the vehicle, perhaps something like "Draisine 1"
    physicalName: string, // The name, that is attached to the vehicle, e.g. "1" for "Draisine 1"
    typeId: number, // The id of the type
    trackerId?: string // A unique id to identify the tracker belonging to that vehicle
}
~~~

### DELETE /api/vehicletype/website/:vehicleId

**Description:**

Delete a vehicle with a certain uid.

## VehicleType

### GET /api/vehicletype/website

**Description:**

Used to get a list of all vehicle types that are currently registered.

**Responsebody:**

~~~typescript
[
    {
        uid: number, // A unique id of a vehicle type
        name: string, // A descriptive name of the vehicle type, e.g. "Draisine", "High-Speed Train",..
        description?: string // Perhaps a description of the type of vehicle, that is falls into this category
    }
,...
]

~~~

### POST /api/vehicletype/website

**Description:**

Update or create a vehicle type.

**Requestbody:**

~~~typescript
{
    uid?: number, // Null, if creating vehicle type, some other value otherwise
    name: string, // A descriptive name of the vehicle type, e.g. "Draisine", "High-Speed Train",..
    description?: string // Perhaps a description of the type of vehicle, that is falls into this category
}
~~~

### DELETE /api/vehicletype/website/:typeId

**Description:**

Delete a vehicle type with a certain uid.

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

### POST /api/trackupload/website

**Description:**
Upload the data.

**Requestbody:**
~~~typescript
{
    start: string, //e.g. Malente
    end: string, // e.g. Lütjenburg
    path: FeatureCollection<Point, GeoJsonProperties>; // The track as a geojson
}
~~~

## User management for website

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