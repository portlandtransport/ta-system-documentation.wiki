Welcome to the ta-system-documentation wiki, documenting the Transit Appliance Project.

The Transit Appliance Project is a non-profit, open source project of Portland Transport, an Oregon 501(c)(3) organization.

The mission of the project is to provide passively available, easy to consume, information about transit and other non-auto mobility options in the community in the Portland-Vancouver metro area. We do this by installing transit arrival screens in locations where people gather near transit: cafes, schools, office and apartment lobbies, etc.

```mermaid
architecture-beta
    group dreamhost(cloud)[Dreamhost]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db

    group api(firebase)[Firebase]

    service db(database)[Database] in api
    service disk1(disk)[Storage] in api
    service disk2(disk)[Storage] in api
    service server(server)[Server] in api

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
