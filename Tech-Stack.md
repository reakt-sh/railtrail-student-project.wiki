## Backend

### ExpressJS

[ExpressJS](https://expressjs.com/) is the core framework of the API in the backend. It is a stable, very popular framework. It still has some pitfalls, that users have to be aware of. E.g., whenever an async-function throws Errors/Exceptions, these have to be manually caught, as the server crashes otherwise. In its core it runs single-threaded JavaScript. RailTrail uses the TypeScript version of ExpressJS to obtain some type-safety.

### winston

As an easy to use framework for some basic logging, we chose [winston](https://github.com/winstonjs/winston) as the logging framework. It has several different logging levels (such as `info`, `warn`, `error` and `silly`)  and can be combined with `morgan` for request logging. 

### JWT

[JSON Web Tokens](https://jwt.io/) are a simple way and the industry standard to authenticate users. They can also be used to safely store session-information. E.g. usernames can be stored within the JWTs and read out whenever needed (providing the knowledge of the access token secret).

### Zod

[Zod](https://zod.dev) is our go to library for schema validation. It allows advanced types and can automatically infer TypeScript types.

### Turf.js

[Turf.js](https://turfjs.org/) is a javascript library that includes many operations for geospatial analysis and working with GeoJSON. It allows projecting points onto lines and converting between different GeoJSON-types.

### Prisma ORM

[Prisma ORM](https://www.prisma.io/) is an allround ORM for typescript. For further explanation, the according [Wiki-page](https://github.com/kieler/RailTrail/wiki/Database-model#prisma) is referred.

## Website

### NextJS

TODO

### LeafletJS

TODO