## Getting started with Gorilla

### Overview

See [here](Overview) for a basic overview of what Gorilla does and does not do.

### Searching the wiki
To search this wiki use the "Search" field in the GitHub navigation bar above. Then on the search results page select the "Wiki" option or [click here](https://github.com/1dustindavis/gorilla/search?q=&type=Wikis&utf8=%E2%9C%93).

### Requirements:

#### Web Server

A basic Gorilla server is simply a web server. You do not need the Gorilla binary installed on the server.  You can set up a Gorilla server on any platform that supports a web server. You can use Linux, Windows or even a NAS appliance as a Gorilla server.  You are simply setting up a filesystem on a web server for clients to access.

Your web server will need to host at least one catalog, manifest, and package (example [catalog](https://github.com/1dustindavis/gorilla/blob/master/examples/example_catalog.yaml) [manifest](https://github.com/1dustindavis/gorilla/blob/master/examples/example_manifest.yaml)).

#### A Computer to administer your Gorilla server

This will ideally store a local copy of your Gorilla catalogs, manifests, and packages (more on those later) in the form of a git repository.

#### User / Client Machines

These are your users machines that you want to install updates and packages on via Gorilla. Gorilla must be installed as a service or scheduled task on all client machines.

The easiest way to start is by downloading the current packaged release here:
https://github.com/1dustindavis/gorilla/releases

Then follow the walkthrough here: [[Demonstration Setup]] to setup a demo client.