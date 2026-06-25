Our Raspberry Pi Kiosk stack uses Raspberry Pi OS to boot and then load the Chromium web browser in kiosk mode, loading an HTML/JavaScript page from disk that functions as a "JavaScript Loader" that will poll multiple configuration repositories until it finds the intended configuration (based on the Ethernet MAC address of the processor as a unique identifier).

The JavaScript loader will then attempt to find the application code on multiple code servers. Upon successfully pinging a code server for the HTML/JavaScript single page app, it will load the app in the browser.

We currently operate three versions of the kiosk stack:
* 5.x series? - Raspberry Pi OS based on Debian Jessie - Running on Pi 3
* 6.x series? - Raspberry Pi OS based on Debian Buster
* 7.x series - Raspberry Pi OS based on Debian Trixie - Running on Pi 4 and 5 (not performant on Pi 3)

(more detail to come, also want to include the current recipe for the stack under Debian Trixie)