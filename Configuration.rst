===============
 Configuration
===============

While most of the behavior of the RailTrail System is fixed and determined by the
relevant TypeScript Code, there are some points where the behavior of certain
components can be adjusted to the specific deployment setting.

Environment variables
=====================

As is common for server applications, some environment variables control exactly how the server applications behave.
When `deploying using docker compose`_ these should already be set to sensible defaults, 

In addition, the vehicle simulator is also configured using environment variables.

.. _`deploying using docker compose`: https://github.com/kieler/RailTrail/wiki/Deployment-of-server-&-website#deployment-to-production

Backend Server
--------------

The Backend Server uses various environment variables for configuration. The default values can be found in ``Server/.env``.
Do note however, that the values in there are expanded using dotenv-expand_

``DATABASE_URL``
    The URL of the PostgreSQL database the backend uses. See the `relevant Prisma documentation`_ for the specific syntax.
``INIT_USR``
    The username for the initial administrative user.
``INIT_PWD``
    The password for the initial administrative user.
``SERVER_PORT``
    The TCP port where the backend will listen for connections

.. _dotenv-expand: https://github.com/motdotla/dotenv-expand
.. _`relevant Prisma documentation`: https://www.prisma.io/docs/concepts/database-connectors/postgresql

Website Server
--------------

The Next.js Website server similarly has some configuration using environment variables.

``BACKEND_URI``
    The URI from where the **Website Server process** can access the backend. This URI MAY be not reachable from the web browser of the users.
``HOSTNAME``
    The hostname on which the Website Server will be offered. MAY be unset.
``PORT``
    The TCP port where the website will be offered over HTTP.

vehicle simulator
-----------------

The vehicle simulator is also configured using environment variables. This is only an short overview over these variables.
For more details, please refer to the README_

``BACKEND_URI``
    The URI where the simulated tracker reports should be sent.
``MODE``
    The operation mode of the vehicle simulator. Valid values are "single", "column", "collision"
``SPEEDUP_FACTOR``
    The factor by which the recorded tracks should be speed up. Valid values are positive numbers. 

.. _README: https://github.com/kieler/RailTrail/blob/development/vehicle-simulator/README.md

Configuration Files
===================

Website Server
--------------

Next.js also has a configuration file (``Website/next.config.js``) that can be used to further modify the behavior of
Next.js. This MAY be needed when running the RailTrail Website in very specific, non-default deployments. Note that you
can not use the published docker image when you need to modify this config file, you MUST instead build the image yourself.

For the available options, please refer to the `Next.js documentation`_

.. _`Next.js documentation`: https://nextjs.org/docs/app/api-reference/next-config-js
