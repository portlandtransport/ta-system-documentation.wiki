## Current short-term Workplan
* ~~Develop 'overlay content' capability to show something useful during the period when we are loading our web app. This is a specific requirement of the Library pilot project.~~ [Delivered]
* Add support for Canby Area Transit agency to support screen location near the Oregon City Transit Center. [In process - issues with GTFS-RT content being investigated]
* Add support for C-Tran agency to expand our service area and provide info in portions of TriMet service area where C-Tran also provides service (e.g., Lloyd District). [In process - investigating issues with GTFS-RT access]

## Prospective Workplan Ideas
* Replace current "uptime dashboard" system, which is a set of Perl scripts working with file system data, with a time-series database and more modern code maintained in GitHub. Might also upgrade the framework which currently tracks the health of individual processors/application screens to include a 'site' data level that could for example comprehend when a processor is replaced during a service call and continue to track health across the history of the site.
* Adopt the use of rpi-image-gen to build our Raspberry Pi kiosk images, with a goal of creating a leaner install that would allow all the modern features of Raspberry Pi OS (like Raspberry Pi Connect remote access) to run performantly on our base of Pi 3 hardware (and ideally fit on 8GB boot media). Using latest Raspberry Pi OS/Debian would also improve security, although we have not experience any exploits in the 15 year history of the project.
* Move our primary display application to a more modern web framework (currently using jQuery from more than 10 years ago).
* Create a tool that alerts when a transit agency update modifies stops that are included in an active site configuration
* Create a tool that suggests stop/line combinations for a given location