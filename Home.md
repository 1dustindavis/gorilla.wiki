## Getting started with Gorilla

#### Web Server

Gorilla uses any basic web server to host content for clients to download. Any web server that responds to https requests should work.

Your web server will need to host at least one catalog, manifest, and package (example [catalog](https://github.com/1dustindavis/gorilla/blob/master/examples/example_catalog.yaml) here and example [manifest](https://github.com/1dustindavis/gorilla/blob/master/examples/example_manifest.yaml) here).


#### Windows Clients

These are the devices where you want to install and manage applications. Gorilla is typically installed as a service or scheduled task to run every 60-120 minutes.

The current packaged release can be downloaded here:
https://github.com/1dustindavis/gorilla/releases