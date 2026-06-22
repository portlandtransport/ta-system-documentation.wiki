Welcome to the ta-system-documentation wiki, documenting the Transit Appliance Project.

The Transit Appliance Project is a non-profit, open source project of Portland Transport, an Oregon 501(c)(3) organization.

The mission of the project is to provide passively available, easy to consume, information about transit and other non-auto mobility options in the community in the Portland-Vancouver metro area. We do this by installing transit arrival screens in locations where people gather near transit: cafes, schools, office and apartment lobbies, etc.

The screens make use of single-page Javascript display applications, running on a Raspberry Pi web kiosk stack.

The overall system has multiple components maintained over several repositories:

* ta-apps - the Javascript display applications
* ta-config-tool - a Javascript application that is used to maintain the configuration of what a given kiosk should display (e.g., which transit stops on which lines, along with other ancillary information)
* ta-firebase-services - web services for exposing the data in our firebase stores
* ta-rpi-launcher - the scripts used in the web kiosk to query the configuration to display
* [not yet in a repo] - utilities to ingest GTFS data about the transit systems we serve
* [not yet in a repo] - back-end utilities for reporting uptime and downtime info for each installation

```mermaid
architecture-beta
    group Transit Appliance Architecture(cloud)[system]

    service db(database)[Configs store] in system
    service db(database)[Stops store] in system
    service server(server)[Configuration App] in system

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db



