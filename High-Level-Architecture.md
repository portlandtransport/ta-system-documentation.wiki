The screens make use of single-page JavaScript display applications, running on a Raspberry Pi web kiosk stack.

The overall system has multiple components maintained over several repositories:

* ta-apps - the JavaScript display applications
* ta-config-tool - a JavaScript application that is used to maintain the configuration of what a given kiosk should display (e.g., which transit stops on which lines, along with other ancillary information)
* ta-firebase-services - web services for exposing the data in our firebase stores
* ta-rpi-launcher - the scripts used in the web kiosk to query the configuration to display
* [not yet in a repo] - utilities to ingest GTFS data about the transit systems we serve
* [not yet in a repo] - back-end utilities for reporting uptime and downtime info for each installation, fleet dashboard

New Relic is also used for operational monitoring (web service health, JavaScript errors, etc.) of the display apps.

```mermaid
architecture-beta
    group appliance(cloud)[Transit Appliance]
    service app1(server)[Config Tool] in appliance
    service app2(server)[Ingest GTFS] in appliance
    service app3(server)[Display Apps] in appliance
    service app4(server)[New Relic] in appliance
    service app5(server)[Uptime Dashboard] in appliance
    service db1(database)[Configs Store] in appliance
    service db2(database)[Stops Store] in appliance

    

    app1:R <--> L:db1
    app1:B <-- T:db2
    app2:R --> L:db2
    db1:B --> T:app3
    db2:R --> L:app3
    app3:R --> L:app4
    app3:B --> T:app5





