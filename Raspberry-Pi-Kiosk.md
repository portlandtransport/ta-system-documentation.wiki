Our Raspberry Pi Kiosk stack uses Raspberry Pi OS to boot and then load the Chromium web browser in kiosk mode, loading an HTML/Javascript page from disk that functions as a "Javascript Loader" that will poll multiple configuration repositories until it finds the intended configuration (based on the Ethernet MAC address of the processor as a unique identifier).

The Javascript loader will then attempt to find the application code on multiple code servers. Upon successfully pinging a code server for the HTML/Javascript single page app, it will load the app in the browser.

We currently operate three versions of the kiosk stack:

(more detail to come, also want to include the current recipe for the stack under Debian Trixie)