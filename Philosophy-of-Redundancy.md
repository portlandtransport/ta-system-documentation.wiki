A core principal of the project is that there should be no single points of failure (at least for elements we control) to launching the display application at one of our installations.

To the end, the Stops datastore, Configs datastore, and application code repositories have at least two replicated instances, and the JavaScript loader in our kiosk stack can query the replicated instances iteratively until receiving a successful response.

This philosophy is NOT applied to system elements that are not required to launch a display. For example the configuration tool and dashboard tool are allowed to have single points of failure.