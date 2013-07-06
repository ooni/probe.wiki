The page describes the use cases or stories for the initial release of Ooni. If a use case is present here, everything needed to support it will be present in Ooni's initial release. If a use case is deferred, that doesn't mean it's not important, just that it is not part of the minimal possible first release for Ooni.

Initial Release Use Cases
-------------------------

### User Features

* A field operator downloads and installs Ooni on a dedicated test-bench machine, goes to a specific location on the network and tests against M-Lab backends.
* Ooni runs on the command line, on a Debian stable laptop.


### M-Lab Deployment & Management

* The Ooni/M-Lab team  are aware of the overall level of functionality of Ooni across M-Lab.
* The Ooni/M-Lab team identify a new build of Ooni, and conclude that it is stable and ready to deploy on M-Lab.
* The Ooni/M-Lab team non-destructively upgrade all of M-Lab infrastructure to a new stable build of Ooni.


### Record Quality & Usefulness

* An employee of a human rights organization downloads tarballs of Ooni records from M-Lab. Their highly-technical analyst unpacks and examines them.
* Published data includes only records of client-initiated active measurements.
* Ooni's records include both the probe and backend version numbers.


Future Release Use Cases
------------------------

* Historical data about the functionality of the Ooni service allows a data consumer to identify which parts of the data may be unreliable.
* A NetTest developer can implement and run their own Ooni tests.
* A human rights organization views Ooni data in a visualization and query-support tool.
* Analysis of data produced by Ooni allows us to reach useful conclusions about censorship.
* A citizen in an oppressive regime can use Ooni safely.
* The Ooni community can contribute new tests to the core Ooni platform
* If the reporting channel fails during a test, the client can recover and resume reporting.