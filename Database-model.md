# Introduction
RailTrail uses [Prisma](https://www.prisma.io/docs) and [PostgreSQL](https://www.postgresql.org/) to store, access and manage datasets.

The documentation below describes the currently present datamodels, their purpose and properties and additionally their relation to each other.
In the implementation these models can be accessed with the database service which can be imported via
```ts
import database from "./database.service"
```
for any other service.

# Models
The models are implemented via [Prisma](https://www.prisma.io/docs) which allows developers to update typescript objects and database schema in one process and functions as an ORM in such a way that even [Migration](https://www.prisma.io/docs/concepts/components/prisma-migrate) is possible.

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

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name | string | unique name for the type of vehicle |
| icon| string | unique icon name for visualization for the frontend |
| description | Optional[string] | textual description for further information about the point of interest |

**Relations**
| model | type | description |
| --- | --- | --- |
| vehicle | 1:n | Multiple vehicles can share the same type |


## Vehicle
Virtually represents the vehicles on the tracks.

**Properties**
| property | type | description |
| --- | --- | --- |
| uid | integer | global unique identifier  |
| name | string | local unique identifier - the name is unique for the assigned track but can be used on another track. A running example would be the numbers sprayed on the vehicles in the physical world |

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