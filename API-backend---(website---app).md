# Introduction
The syntax for the Requestbody and Responsebody will be a mixture of Typescript and JSON. That means a valid example for {hello?: string} would be {hello: "hello"} and also {}
## Login
### POST /api/login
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
### GET /api/init/track/:trackId
**Description:** Init data for a specific track. Only for authenticated users.

**Responsebody:** 
~~~typescript
{
    trackId: number
    trackName: string
    trackPath?: GeoJSON.GeoJSON,
    trackStart: string
    trackEnd: string
    pointsOfInterest: PointOfInterest[]
}
~~~
with PointOfInterest
~~~ typescript
{
    type: POIType
    name?: string
    pos: Position,
    isTurningPoint: boolean
}
~~~
and POIType
~~~typescript
 {
    None,
    LevelCrossing,
    LesserLevelCrossing,
    LeastLevelCrossing,
    Stops,
    TrackEnd,
    //...
}
~~~

### GET /api/init/tracks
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
### PUT /api/init
**Description:** Get track inforamtion for specific position

**Requestbody: **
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
    trackId: number
    trackName: string
    trackPath?: GeoJSON.GeoJSON,
    trackStart: string
    trackEnd: string
    pointsOfInterest: PointOfInterest[]
}
~~~
and PointOfInterest
~~~typescript
{
    type: POIType
    name?: string
    pos: Position,
    isTurningPoint: boolean
}
~~~

## Vehicles
### GET /api/vehicles/:trackId
**Description:** List the vehicles with their position on the track

**Responsebody:**
~~~typescript
[
{
    id: number
    pos: Position
    headingTowardsUser?: boolean
    heading?: number  // between 0 and 360
},...
]
~~~

### PUT /api/vehicles
**Description:** Shares position of app with the server and requests information about close vehicles.

**Requestbody:**
~~~typescript
{
    vehicleId?: number
    pos?: Position
    speed?: number
    timestamp?: number
    direction?: number
}
~~~
**Responsebody:**
~~~typescript
{
    vehicleId?: number // Vehicle id of the user (in case change was detected?)
    vehiclesNearUser: Vehicle[] // Vehicles that should be marked on the map
    distanceTraveled?: number // Usage stat in the top of the app (in meters)
    distanceToNextCrossing: number // in meters
    distanceToNextVehicle: number // in meters
    passingPosition?: Position // Only set if needed
}
~~~

## User management for website
This still needs to be implemented but this is a first concept. 

### GET /users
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

### POST /users
**Description:** Used to add a user with a fixed password that later needs to be changed. Only for logged in users.

**Requestbody:**
~~~typescript
{
username: string,
password: string
}
~~~


### PUT /users/:userId
**Description:** Used to change the own password. Only for logged in users.

**Requestbody:**
~~~typescript
{
oldPassword: string,
newPassword: string
}
~~~

### DELETE /users/:userId
**Description:** Used to delete user with `userId`. Only for logged in users.