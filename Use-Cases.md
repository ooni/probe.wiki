**Ooni** • [[Threat-Model]] • [[Roles]] • **Use-Cases** • [[Threats]] • [[Impacts]] • [[Disclosure]]
- - -

**Contents**
     * [User Features](Use-Cases#user-features)
     * [M-Lab Deployment & Management](Use-Cases#m-lab-deployment-&-management)
     * [Record Quality & Usefulness](Use-Cases#record-quality-&-usefulness)


The page describes the use cases or stories for the initial release of Ooni. If a use case is present here, everything needed to support it will be present in Ooni's initial release. If a use case is deferred, that doesn't mean it's not important, just that it is not part of the minimal possible first release for Ooni.

Initial Release Use Cases
-------------------------

### User Features

A field operator, who is a well trained [Probe Operator](Roles#probe-operator), downloads and installs `ooni-probe` on a dedicated test-bench machine, goes to a specific location on the network and tests against `oonib` on M-Lab infrastructure, provided by the [Backend Operator](Roles#backend-operator):

1. The [Probe Operator](Roles#probe-operator) installs `ooni-probe` on a dedicated test-bench machine.
  * This machine is configured to minimize interference with `ooni-probe` measurements.  For example, it should not run other networking applications.
1. The [Probe Operator](Roles#probe-operator) invokes `ooni-probe` with an MLab-specific configuration which includes directory service connection details.
  1. `ooni-probe` contacts a directory service, provided by the [Directory Service Operator](Roles#directory-service-operator), and learns connection info for collector(s) and test helpers.
  1. `ooni-probe` contacts a collector, provided by a [Backend Operator](Roles#backend-operator), to fetch test deck(s).
  1. `ooni-probe` executes net-tests as specified by the test deck; these may interact with test helpers, provided by a [Backend Operator](Roles#backend-operator); they also interact with unaffiliated sites and network infrastructure.
  1. As `ooni-probe` executes net-tests, it updates a report on the collector, provided by the [Backend Operator](Roles#backend-operator).
1. If the [Probe Operator](Roles#probe-operator) is sensitive to [forensics risk](Threats#wiki-probe-operator-usage-exposure-from-local-forensics), they take precautions to sanitize the probe machine or network infrastructure.
  * [Issue #145](https://github.com/TheTorProject/ooni-probe/issues/145): Is this an "Initial Release" use case?  If so, do we need documentation for this?

* **Note:** `ooni-probe` runs on the command line, on a Debian stable laptop.


### M-Lab Deployment & Management

* The Ooni/M-Lab team are aware of the overall level of functionality of Ooni across M-Lab.
* The Ooni/M-Lab team identify a new build of Ooni, and conclude that it is stable and ready to deploy on M-Lab.
* The Ooni/M-Lab team non-destructively upgrade all of M-Lab infrastructure to a new stable build of Ooni.

**Roles:**

*Note:* These responsibility prescriptions may not be accurate.  See [Ticket #146](https://github.com/TheTorProject/ooni-probe/issues/146).

* The Ooni team plays the role of [Core Developer](Roles#core-developer) and [Net-Test Developer](Roles#net-test-developer), so they are responsible for clearly documenting `oonib`, `ooni-probe`, and the integration interface with `mlab-ns`.
* The MLab team plays the role of [Publisher](Roles#publisher), and is responsible for aggregating reports from `oonib` collectors and publishing that data.
* *Both* teams play the role of [Backend Operator](Roles#backend-operator), responsible for operational management of `oonib`.  The responsibilities are separated out as follows so that there is a single organization solely responsible for a given detail.  (This reduces confusion, especially in the case of emergencies.)
  * **MLab** - verifying official test inputs & test decks.
  * **Ooni** - release schedule.
  * **Ooni** - unit testing, package-management testing.
  * **MLab** - deployment integration testing - ensuring a new release will properly deploy on MLab infrastructure.
  * **MLab** - executing deployments and upgrades of new `oonib` software onto live "staging" infrastructure.
  * **MLab** - Ensuring `oonib` collectors are correctly configured to serve the blessed test decks.
  * **Ooni** - operational integration testing - ensuring a live staging environment performs as expected.
  * **MLab** - executing deployments and upgrades of new `oonib` software onto live "production" infrastructure.
  * **Ooni** - operational smoke testing - ensuring a live production environment passes basic sanity checks.
  * **MLab** - infrastructure monitoring - noticing when something goes wrong with MLab networking, VM resources, etc...
  * **Ooni** - application monitoring - noticing when a collector or net-test is behaving unexpectedly.
  * **MLab** - Fire Fighting - Quickly responding to emergency situations.

### Record Quality & Usefulness

1. An [Analyst](Roles#analyst), such as an employee of a human rights organization, downloads tarballs of Ooni records from M-Lab, which serves as the [Publisher](Roles#publisher).
1. As the [Publisher](Roles#publisher), MLab is responsible to ensure data includes only records of client-initiated active measurements.
1. The Ooni [Core Developers](Roles#core-developer) ensures Ooni's records include both `ooni-probe` and `oonib` version numbers (for both collectors and test helpers).


Future Release Use Cases
------------------------

* Historical data about the functionality of the Ooni service allows a [Reader](Roles#reader) to identify which parts of the data may be unreliable.
* A community of [Net-Test Developers](Roles#net-test-developer) implement and distribute their own Ooni tests.
* A community of [Probe Operators](Roles#probe-operator) run net-tests using their own input sets.
* [Analysts](Roles#analyst) (human rights organizations) view Ooni data in a visualization and query-support tool.
* Analysis of data produced by Ooni allows us to reach useful conclusions about censorship.
* Citizens in oppressive regimes can participate in various ways:
  * As a [Reader](Roles#reader), they can safely read reports about their Internet access.
  * As a [Probe Operator](Roles#probe-operator), they can acquire and run `ooni-probe` with a clear understanding of the risk that poses to them.
  * As a [Net-Test Developer](Roles#net-test-develoepr), they can develop and distribute net-tests that address previously unmeasured censorship techniques, especially those relevant to their Internet access.
* The Ooni community of [Net-Test Developers](Roles#net-test-developer) can contribute new tests to the core Ooni platform.
  * Submitted net-tests could be incorporated into new core releases of Ooni.
  * Extensions could allow [Probe Operators](Roles#probe-operator) and [Backend Operators](Roles#backend-operator) to use net-tests which are not included in the core Ooni distribution.
* If the reporting channel fails during a test, `ooni-probe` can recover and resume reporting.
