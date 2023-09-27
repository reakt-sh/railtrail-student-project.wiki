# Introduction
RailTrail uses [Prisma](https://www.prisma.io/docs) and [PostgreSQL](https://www.postgresql.org/) to store, access and manage datasets.

The documentation below describes the currently present datamodels, their purpose and properties and additionally their relation to each other.
In the implementation these models can be accessed with the database service which can be imported via
```ts
// Example import
import database from "./database.service"
```
for any other service.

# Prisma
We use Prisma to design our models and update our system accordingly, therefore we would like to give a quick introduction to prisma to understand which files influence our system, which are automatically generated and which would need changing during development.

> :warning: **Disclaimer**: This following section is **not** a tutorial on how to use prisma! It is a very simplified description how we are using Prisma in the Railtrail Project and which benefits we are gathering from it.<br>
For specific information regarding Prisma please refer to the [original Prisma documentation!](https://www.prisma.io/docs)

## Prisma Schema
Prisma is an object-relational mapping (ORM) tool which not only allows database access via typescript models but also automatically generates and updates typescript code for said models beside updating the connected database's schema depending on the models.

The foundation for prisma is one file: `prisma/schema.prisma` . This file describes the following
* which client should be used to generate code
* where our databse is located
* which data should be generated and maintained, aka our models

## Usage
### prisma generate
Via the command `prisma generate` Prisma uses the generator `PrismaClient`, which we described in the Prisma Schema, to interprete our described models into typescript code.

This not only includes the direct models we designed but also interfaces for object deconstructions, relations between the models, functions based around these models and functionality on scenarios (for example: The result by deletion).

All this generated code can then be accessed via
```ts
// Example: Import model user from prisma
import { User } from "@prisma/client"
```
in the whole project.

All data within this `@prisma/client` is either default prisma or specific automatically generated code for our project resulting in only to apply changes to `prisma/schema.prisma` to change for example a data type.

### prisma db push
Via the command `prisma db push` Prisma can update the database schema in our connected database accordingly to the applied changes in our `prisma/schema.prisma`. This results in only to apply changes to `prisma/schema.prisma` to update not only our code but also the connected database. (See also [Migration](https://www.prisma.io/docs/concepts/components/prisma-migrate))

### Seeding
Via the command `ts-node prisma/seed.ts` a script will be executed which initializes the database for our system.
The script checks if any user , types for point of interest and types for vehicles are present. If no data is present, data will be inserted into the database accordingly to ensure a functional environment for example the adminstrative website.


All three commands will be executed at start of the service.

<hr>

# Models
The database service is implemented with modularity in mind. Therefore each similar model is sharing one controller that handles access via prisma for these models. These controller can be found in `Server/src/services/db`.
The following models are currently available:

| Model | Description | Managed by |
|---|---|---|
| [User](#user) | login data for the adminstrative website **only**! | UserController |
| [POIType](#poitype) | the type of a point of interest like a lesser level crossing or place to rest | POIController |
| [POI](#poi) | point of interest on the driveable track | POIController |
| [Track](#track) | representation of driveable track | TrackController |
| [VehicleType](#vehicleType) | the type of a vehicle (e.g. 'Trolley', 'Train') | VehicleController |
| [Vehicle](#vehicle) | representation of a vehicle | VehicleController |
| [Tracker](#tracker) | gps tracker that are mounted on the vehicle | TrackerController |
| [Log](#log) | gps data received from a tracker and/or app to a given point of time | LogController |

Each `save(...)` and `update(...)` method of a controller is using an interface of prisma so that updating these methods is not necessary!   

## User
Represents the login data provided for the adminstrative website.

**Properties**
| property | type | description |
| --- | --- | --- |
| username | string | unique indicator for the user |
| password | string | hashed password |

**Relations**
| No relations |
|---|

## POIType
Represents the type of a POI. Multiple POIs can have the same type but each POI can have only one type.
Deleting a POIType will result in deleting all connected POIs.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name| string | unique name for the type. Example would be: Lesser Level Crossing, Picnic Place |
| icon| string | unique icon name for visualization for the frontend |
| description | Optional[string] | textual description to further describe the POIType |

**Relations**
|  | type | description |
| --- | --- | --- |
| poi | 1:n | Multiple POIs can share the same type |


## POI
POI stands for 'Point of Interest' and represents a specific point of interest on a track in the world.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name | string | name of the point of interest |
| description | Optional[string] | textual description for further information about the point of interest |
| position | JSON | GeoJSON representing the position of the point of interest on the globe |
| isTurningPoint | Boolean | indicator if at the point of interest is enough place to turn a small vehicle like a trolley |

**Relations**
|  | type | description |
| --- | --- | --- |
| type | n:1 | Each POI has exactly one type but multiple POIs can share the same type |
| track | n:1 | Each POI is on exactly one track but multiple POIs can share the same track |

## Track
A Track is a virtually modelled representation of  a railway between exactly two endpoints.
Deleting a track will result in deleting all connected POIs.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| start | string | first endpoint of the track. Interchangeable with `stop` |
| stop | string | second endpoint of the track. Interchangeable with `start`|
| data | JSON | GeoJSON representation of the track |

**Relations**
| | type | description |
| --- | --- | --- |
| poi | 1:n | Multiple POIs can be present on one Track but they can't be on multiple tracks at once |
| vehicle | 1:n | Multiple vehicles can drive on the same Tracke but not on multiple tracks at once |



## VehicleType
A type further describing a vehicle. Examples would be `trolley` or `train`.
Deleting a type will result in a soft-delete for the type and a cascading soft-delete for all vehicles of said type.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name | string | unique name for the type of vehicle |
| icon| string | unique icon name for visualization for the frontend |
| description | Optional[string] | textual description for further information about the point of interest |
| inactive | boolean | status of the type entry in the database (Soft-Delete). Default Value: False

**Relations**
| model | type | description |
| --- | --- | --- |
| vehicle | 1:n | Multiple vehicles can share the same type |


## Vehicle
Virtually represents the vehicles on the tracks.
Deleting a vehicle will result in a soft-delete.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name | string | local unique identifier - the name is unique for the assigned track but can be used on another track. A running example would be the numbers sprayed on the vehicles in the physical world |
| inactive | boolean | status of the vehicle entry in the database (Soft-Delete). Default Value: False

**Relations**
| | type | description |
| --- | --- | --- |
| type | n:1 | Multiple vehicles can share the same type but only one type can be assigned to a vehicle |
| track | n:1 | Multiple vehicles can be on the same track but one vehicle can't be on multiple tracks |
| tracker | n:1 | Multiple trackers can be mounted on one vehicle |
| logs | n:1 | Multiple logs can be used to determine the position of one vehicle |


## Tracker
Representation of our permanent trackers - Oyster 3 at the moment of writing.
We don't register app instances because these are of temporary nature.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | string | global unique identifier - in this case it is the EUI of the Oyster3 trackers |
| data | Optional[JSON] | Additional data field for statistical data. Can be later used for other projects |

**Relations**
| | type | description |
| --- | --- | --- |
| vehicle | n:1 | Multiple trackers can be mounted on one vehicle |
| logs | 1:n | One tracker can create multiple logs in it's lifecycle |


## Log
A log is a representation of gps data at a given point of time. These can be created by our registered trackers ,that are mounted on the vehicles, and app instances.
To avoid register app instances as trackers and fill our database with multiple inactive trackers and additionally avoid to get direct personal data, the `trackerId` can be set to `undefined` if it is an app instance. 


**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier |
| timestamp | Date | time when the log was issued |
| position | JSON | gps data where the tracker / app instance was at that moment |
| heading | float | degree in which the tracker / app instance was heading towards |
| speed | float | speed at that moment of the tracker / app instance |
| battery | Optional[float] | battery status for trackers. Can be set to `undefined` for app instances |
| data | Optionnal[JSON] | additional json field for additional data from the trackes. Can be used in other projects |

**Relations**
| | type | description |
| --- | --- | --- |
| vehicle | n:1 | Multiple logs can be used to determine the current position of one vehicle |
| tracker | n:1 | Multiple logs can be created by one tracker |