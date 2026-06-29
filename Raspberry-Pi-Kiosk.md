Our Raspberry Pi Kiosk stack uses Raspberry Pi OS to boot and then load the Chromium web browser in kiosk mode, loading an HTML/JavaScript page from disk that functions as a "JavaScript Loader" that will poll multiple configuration repositories until it finds the intended configuration (based on the Ethernet MAC address of the processor as a unique identifier).

The JavaScript loader will then attempt to find the application code on multiple code servers. Upon successfully pinging a code server for the HTML/JavaScript single page app, it will load the app in the browser.

The current kiosk code is found in the [ta-rpi-launcher](https://github.com/portlandtransport/ta-rpi-launcher) repo.

We currently operate three versions of the kiosk stack:
* 5.x series - Raspberry Pi OS based on Debian Bullseye - Running on Pi 3 and Pi 4
* 6.x series - Raspberry Pi OS based on Debian Bookworm - Running on Pi 4 and 5 (not performant on Pi 3)
* 7.x series - Raspberry Pi OS based on Debian Trixie - Running on Pi 4 and 5 (not performant on Pi 3)

[[Recipe for Building 7.x on Trixie]]

[[3D printed case]]