# Release 1.7.0

## Components
- [Kalki Main Repository v1.7.0](https://github.com/SEI-TAS/kalki-node-setup/releases/tag/v1.7.0)
- [Kalki Main Controller v1.7.0](https://github.com/SEI-TAS/kalki-controller/releases/tag/v1.7.0)
- [Kalki Umbox Controller v1.7.0](https://github.com/SEI-TAS/kalki-umbox-controller/releases/tag/v1.7.0)
- [Kalki Device Controller v1.7.0](https://github.com/SEI-TAS/kalki-device-controller/releases/tag/v1.7.0)
- [Kalki Dashboard v1.7.0](https://github.com/SEI-TAS/kalki-dashboard/releases/tag/v1.7.0)
- [Kalki Database Library v1.7.0](https://github.com/SEI-TAS/kalki-db/releases/tag/v1.7.0)
- [Kalki IoT Interface v1.7.0](https://github.com/SEI-TAS/kalki-iot-interface/releases/tag/v1.7.0)
- [Kalki Umboxes v1.7.0](https://github.com/SEI-TAS/kalki-umboxes/releases/tag/v1.7.0)

## Major Features

* Added support for storing device credentials in DB.
* [Dashboard] Added UI to configure Policy Rules, now stored in DB.
* [Dashboard] Added UI to visualize Policy Rules in a graph.
* [Dashboard] Restructured configuration menus and options.
* [Dashboard] Dockerized Dashboard, so it can compile and run without installing sbt, inside a two-stage docker container.
* Added tester that helps testing specific umboxes, along with instructions on how to use it for existing ones.
* Added support for deployment configs, to allow for specific configs of a DB for a specific deployment.
* Added functionality to change host and ip address in config files, if needed.
* Added flag to skip tests, enabled when building full nodes to make it faster.
* Added support for optional no-db control node, since in docker-compose yml version 2 (for Ubuntu 32 bit), healtchecks are not supported, and DB container has to be started separately.
* Fixed bug for docker image names with a backslash.
* Fixed bug where stopping an umbox was not working due to inconsistent API params.
* Fixed bug to avoid detecting a device twice if it is inserted while Device Controller is starting.
* Fixed bug in path for sniffer config for umboxes.
* Fixed bug that was generating an alert twice due to added print calls in sniffer.

# Release 1.6.0

## Components
- [Kalki Main Repository v1.6.0](https://github.com/SEI-TAS/kalki-node-setup/releases/tag/v1.6.0)
- [Kalki Main Controller v1.6.0](https://github.com/SEI-TAS/kalki-controller/releases/tag/v1.6.0)
- [Kalki Umbox Controller v1.6.0](https://github.com/SEI-TAS/kalki-umbox-controller/releases/tag/v1.6.0)
- [Kalki Device Controller v1.6.0](https://github.com/SEI-TAS/kalki-device-controller/releases/tag/v1.6.0)
- [Kalki Dashboard v1.6.0](https://github.com/SEI-TAS/kalki-dashboard/releases/tag/v1.6.0)
- [Kalki Database Library v1.6.0](https://github.com/SEI-TAS/kalki-db/releases/tag/v1.6.0)
- [Kalki IoT Interface v1.6.0](https://github.com/SEI-TAS/kalki-iot-interface/releases/tag/v1.6.0)
- [Kalki Umboxes v1.6.0](https://github.com/SEI-TAS/kalki-umboxes/releases/tag/v1.6.0)

## Major Features

* Added support for storing device credentials in DB.
* [Dashboard] Added UI to configure Policy Rules, now stored in DB.
* [Dashboard] Added UI to visualize Policy Rules in a graph.
* [Dashboard] Restructured configuration menus and options.
* [Dashboard] Dockerized Dashboard, so it can compile and run without installing sbt, inside a two-stage docker container.
* Added tester that helps testing specific umboxes, along with instructions on how to use it for existing ones.
* Added support for deployment configs, to allow for specific configs of a DB for a specific deployment.
* Added functionality to change host and ip address in config files, if needed.
* Added flag to skip tests, enabled when building full nodes to make it faster.
* Added support for optional no-db control node, since in docker-compose yml version 2 (for Ubuntu 32 bit), healtchecks are not supported, and DB container has to be started separately.
* Fixed bug for docker image names with a backslash.
* Fixed bug where stopping an umbox was not working due to inconsistent API params.
* Fixed bug to avoid detecting a device twice if it is inserted while Device Controller is starting.
* Fixed bug in path for sniffer config for umboxes.
* Fixed bug that was generating an alert twice due to added print calls in sniffer.

