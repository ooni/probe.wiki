# Threats

This is part of Ooni's [[Threat-Model]].

This document outlines hypothetical security risks for Ooni's associated [[Roles]].

Security vulnerabilities do not go here!  They should be tracked as [issue tickets](https://github.com/TheTorProject/ooni-probe/issues?state=open) or if they are sensitive, please contact the developers confidentially (see [TODO](Threats#todo) below).

## Taxonomy

This taxonomy comes from a brainstorm of potential threats.  If you realize potential threats not covered here, or you propose a more useful organization, let [Nathan](Communication#nathan-wilcox-least-authority) or [Daira](Communication#daira-hopwood-least-authority) know.

### Bad Report Data

*Note:* These threats involve the production or consumption of report data itself.  An attacker may attempt to modify or influence report data, *or* they may use report data to compromise privacy.

*Note:* These threats are distinct from [Resource Abuse](Threats#resource-abuse) in which an attacker compromises Ooni-related infrastructure, or other infrastructure for general abuse.

**Inaccurate Report Data** - which is inaccurate or elided leading to inaccurate analyses.

  - Inaccuracy due to Accident

    + <a id="accidentally-false-report-data" href="#wiki-accidentally-false-report-data">Accidentally False Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-accidentally-false-report-data) - incorrect due to bug in any part of system - client, oonib, server, pipeline, data compression algorithm, etc.
    + <a id="accidentally-bug-elided-report-data" href="#wiki-accidentally-bug-elided-report-data">Accidentally Bug-Elided Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-accidentally-bug-elided-report-data) - data loss due to a bug -- *eg* a bug in report file management overwrites a previous report.
    + <a id="accidentally-operationally-elided-report-data" href="#wiki-accidentally-operationally-elided-report-data">Accidentally Operationally-Elided Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-accidentally-operationally-elided-report-data) - data lost due to an accidental service outage, or infrastructure failure.
    + <a id="ill-specified-report-data" href="#wiki-ill-specified-report-data">Ill-Specified Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ill-specified-report-data) - Someone misconceives available tests to detect a particular kind of network interference, but the test actually does not detect that kind of interference.

  - Inaccuracy due to Malice

    + Malicious behavior from outside attackers leveraging bugs in Ooni

      * <a id="maliciously-bug-falsified-report-data" href="#wiki-maliciously-bug-falsified-report-data">Maliciously Bug-Falsified Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-bug-falsified-report-data) - incorrect due to a successful attack on Ooni software itself -- *eg* a collector bug allows overwriting specific fields in previously collected reports.
      * <a id="maliciously-bug-elided-report-data" href="#wiki-maliciously-bug-elided-report-data">Maliciously Bug-Elided Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-bug-elided-report-data) - a vulnerability allows removal of report data -- *eg* the collector allows an attacker to specify report file names, so they choose a colliding name to overwrite a target report.  *eg* a report aggregation acknowledgement protocol is exposed to an attacker, allowing them to cause reports to be removed from a local machine prior to copy to Data Publisher storage.

    + Malicious behavior from outside attackers leveraging operational vulnerabilities

      * <a id="maliciously-operationally-falsified-report-data" href="#wiki-maliciously-operationally-falsified-report-data">Maliciously Operationally-Falsified Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-operationally-falsified-report-data) - operational compromise leading to report modification -- *eg* DOS against a collector during a net-test run results in specific report field inaccuracies.
      * <a id="maliciously-operationally-elided-report-data" href="#wiki-maliciously-operationally-elided-report-data">Maliciously Operationally-Elided Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-operationally-elided-report-data) - operational compromise leading to report loss -- *eg* DOS against a collector during a net-test run.

    + Malicious behavior from outside attackers leveraging control of non-Ooni-related network infrastructure

      * <a id="maliciously-network-falsified-report-data" href="#wiki-maliciously-network-falsified-report-data">Maliciously Network-Falsified Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-network-falsified-report-data) - incorrect due to target networks or hosts identifying and behaving exceptionally to Ooni traffic.
      * <a id="maliciously-network-elided-report-data" href="#wiki-maliciously-network-elided-report-data">Maliciously Network-Elided Report Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-network-elided-report-data) - incorrect due to target networks or hosts identifying and behaving exceptionally to Ooni traffic.

    + Malicious behavior from inside -- the attacker operates one or more components

      * <a id="maliciously-probe-falsified-reports" href="#wiki-maliciously-probe-falsified-reports">Maliciously Probe Falsified Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-probe-falsified-reports) - Generated by a malicious Probe Operator
      * <a id="maliciously-probe-elided-reports" href="#wiki-maliciously-probe-elided-reports">Maliciously Probe Elided Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-probe-elided-reports) - A Probe Operator maliciously witholds report data from a collector.
      * <a id="maliciously-collector-falsified-reports" href="#wiki-maliciously-collector-falsified-reports">Maliciously Collector-Falsified Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-collector-falsified-reports) - Reports are maliciously modified by a Backend Operator
      * <a id="maliciously-collector-elided-reports" href="#wiki-maliciously-collector-elided-reports">Maliciously Collector-Elided Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-collector-elided-reports) - Reports are maliciously dropped or removed by a Backend Operator
      * <a id="maliciously-publisher-falsified-reports" href="#wiki-maliciously-publisher-falsified-reports">Maliciously Publisher-Falsified Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-publisher-falsified-reports) - Reports are maliciously modified by a Publisher
      * <a id="maliciously-publisher-elided-reports" href="#wiki-maliciously-publisher-elided-reports">Maliciously Publisher-Elided Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-publisher-elided-reports) - Reports are maliciously dropped or removed by a Publisher
      * <a id="maliciously-analyst-falsified-reports" href="#wiki-maliciously-analyst-falsified-reports">Maliciously Analyst-Falsified Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-analyst-falsified-reports) - Reports are maliciously modified by an Analyst
      * <a id="maliciously-analyst-elided-reports" href="#wiki-maliciously-analyst-elided-reports">Maliciously Analyst-Elided Reports</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-maliciously-analyst-elided-reports) - Reports are maliciously elided by an Analyst

**"Toxic" Report Data** - whose contents is a risk for someone, even when accurate.

  - Privacy-compromising (actual and perceived)
    + <a id="probe-operator-usage-exposure" href="#wiki-probe-operator-usage-exposure">Probe Operator Usage Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-probe-operator-usage-exposure) - Reports exposing that a Probe Operator uses Ooni Probe
    + <a id="probe-operator-personal-exposure" href="#wiki-probe-operator-personal-exposure">Probe Operator Personal Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-probe-operator-personal-exposure) - Reports exposing personal information of the Probe Operator
    + <a id="backend-operator-usage-exposure" href="#wiki-backend-operator-usage-exposure">Backend Operator Usage Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-backend-operator-usage-exposure) - Reports exposing that a Backend Operator uses Ooni Probe
    + <a id="backend-operator-personal-exposure" href="#wiki-backend-operator-personal-exposure">Backend Operator Personal Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-backend-operator-personal-exposure) - Reports exposing personal information of the Backend Operator
    + <a id="bystander-personal-exposure" href="#wiki-bystander-personal-exposure">Bystander Personal Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-bystander-personal-exposure) - Reports exposing personal information of arbitrary Bystanders -- *eg* a test measurement makes a request to a specific user's Facebook page and includes the result in a report.
    + <a id="private-infrastructure-exposure" href="#wiki-private-infrastructure-exposure">Private Infrastructure Exposure</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-private-infrastructure-exposure) - Reports exposing private infrastructure details -- *eg* a report includes traceroute output which reveals internal IP addresses near the Probe Operator.
  - <a id="illegal-data" href="#wiki-illegal-data">Illegal Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-illegal-data) - Illegal data distinct from privacy exposing data -- *eg* child pornography
  - <a id="injection-attack-data" href="#wiki-injection-attack-data">Injection-Attack Data</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-injection-attack-data) - Data containing injection attacks -- *eg* XSS vectors which end up in published analysis websites.  *eg* Terminal escape vectors which compromise Backend Operators when viewing logs.  *eg* A maliciously crafted test deck compromises Ooni-Probe or a test helper due to parsing bugs or similar attack vectors.

### Bad Non-Report Data

**"Toxic" Non-Report Data** - This potential data gathered "out of band" represents a risk to various roles.

*Note:* This is distinct from [Bad Report Data](Threats#bad-report-data).  In the case of Bad Report Data, an attacker manipulates the storage/publication of the data, *or* they use the publicly available report data to subvert privacy assumptions.  In this section, an attacker relies on non-report data such as web server logs, proxy logs, etc...

  - Privacy-compromising (actual and perceived)
    + <a id="probe-operator-usage-exposure-from-traffic" href="#wiki-probe-operator-usage-exposure-from-traffic">Probe Operator Usage Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-probe-operator-usage-exposure-from-traffic) - Network traffic exposing that a Probe Operator uses Ooni Probe -- *eg* An HTTP Net-Test has an identifiable signature gathered from the target web server.  *eg* An SSL Net-Test has an identifiable signature gathered from passive traffic recording of a handshake.
    + <a id="probe-operator-usage-exposure-from-local-forensics" href="#wiki-probe-operator-usage-exposure-from-local-forensics">Probe Operator Usage Exposure From Local Forensics</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-probe-operator-usage-exposure-from-local-forensics) - A forensic examination of a Probe Operator's host reveals the use and history of Ooni Probe operation.
    + <a id="probe-operator-personal-exposure-from-traffic" href="#wiki-probe-operator-personal-exposure-from-traffic">Probe Operator Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-probe-operator-personal-exposure-from-traffic) - Network traffic exposing personal information of the Probe Operator -- *eg* Net-Test traffic includes filesystem paths, revealing the user name.
    + <a id="backend-operator-usage-exposure-from-traffic" href="#wiki-backend-operator-usage-exposure-from-traffic">Backend Operator Usage Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-backend-operator-usage-exposure-from-traffic) - Network hardware may passively log connections to a test helper, collector, `mlab-ns`, or any other relevant infrastructure, revealing that the Backend Operator runs those services.
    + <a id="backend-operator-personal-exposure-from-traffic" href="#wiki-backend-operator-personal-exposure-from-traffic">Backend Operator Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-backend-operator-personal-exposure-from-traffic) - Network hardware may passively log connections to a test helper, leading to identification of the Backend Operator -- *eg* An `http` test helper includes operating system fingerprints in response headers.
    + <a id="bystander-personal-exposure-from-traffic" href="#wiki-bystander-personal-exposure-from-traffic">Bystander Personal Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-bystander-personal-exposure-from-traffic) - Network traffic exposes personal information of arbitrary Bystanders, for example, due to net test inputs supplied to a test deck. *eg* A Probe Operator provides the URL for a specific Facebook user to Ooni-Probe, and a search over passive network logs matches that particular FaceBook account.
    + <a id="private-infrastructure-exposure-from-traffic" href="#wiki-private-infrastructure-exposure-from-traffic">Private Infrastructure Exposure From Traffic</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-private-infrastructure-exposure-from-traffic) - Network traffic exposing private infrastructure details -- *eg* an `HTTP` net test passes through a Bystander's transparent proxy which adds a header with its IP address.

### Deanonymizing Data Correlation

This category represents a risk to privacy due to correlation from multiple data sources, including report and non-report data.

  - <a id="probe-operator-usage-exposure-from-correlation" href="#wiki-probe-operator-usage-exposure-from-correlation">Probe Operator Usage Exposure From Correlation</a>
  - <a id="probe-operator-personal-exposure-from-correlation" href="#wiki-probe-operator-personal-exposure-from-correlation">Probe Operator Personal Exposure From Correlation</a>
  - <a id="backend-operator-usage-exposure-from-correlation" href="#wiki-backend-operator-usage-exposure-from-correlation">Backend Operator Usage Exposure From Correlation</a>
  - <a id="backend-operator-personal-exposure-from-correlation" href="#wiki-backend-operator-personal-exposure-from-correlation">Backend Operator Personal Exposure From Correlation</a>
  - <a id="bystander-personal-exposure-from-correlation" href="#wiki-bystander-personal-exposure-from-correlation">Bystander Personal Exposure From Correlation</a>
  - <a id="private-infrastructure-exposure-from-correlation" href="#wiki-private-infrastructure-exposure-from-correlation">Private Infrastructure Exposure From Correlation</a>

### Resource Abuse

*Note:* This section is about abusing resources independent of report data or non-report data privacy issues.  Threats involving report or non-report data often also involve resource abuse, so these are distinct, but non-overlapping categories of threat.

**Direct Compromise**

  - <a id="ooni-probe-compromise-via-net-test" href="#wiki-ooni-probe-compromise-via-net-test">Ooni-Probe Compromise via Net-Test</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ooni-probe-compromise-via-net-test) - A vulnerability in a Net-Test allows the network or measurement target hosts to compromise the Ooni-Probe host.
  - <a id="ooni-probe-compromise-via-collector" href="#wiki-ooni-probe-compromise-via-collector">Ooni-Probe Compromise via Collector</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ooni-probe-compromise-via-collector) - A vulnerability in the Collector lookup mechanism, or Collector client allows a malicious lookup service (such as `mlab-ns`) or collector to compromise the Ooni-Probe host.
  - <a id="oonib-compromise-via-test-helper" href="#wiki-oonib-compromise-via-test-helper">oonib Compromise via Test Helper</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-oonib-compromise-via-test-helper) - A vulnerability in a test helper allows a remote attacker to compromise the oonib host.
  - <a id="oonib-compromise-via-collector" href="#wiki-oonib-compromise-via-collector">oonib Compromise via Collector</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-oonib-compromise-via-collector) - A vulnerability in the collector allows a remote attacker to compromise the oonib host.
  - <a id="mlab-ns-compromise-via-client" href="#wiki-mlab-ns-compromise-via-client">mlab-ns Compromise via client</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-mlab-ns-compromise-via-client) - A vulnerability in `mlab-ns` allows a remote attacker to compromise the `mlab-ns` host.

**Direct Denial of Service** <a id="direct-denial-of-service"></a>

*Note:* This section excludes DOS against non-Ooni infrastructure which is leveraged by Ooni infrastructure.  See [Leveraged Attacks](Threats#wiki-leveraged-attacks) below.

  - <a id="ooni-probe-dos" href="#wiki-ooni-probe-dos">Ooni-Probe DOS</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ooni-probe-dos) - Resource usage patterns of Ooni-Probe allow remote attackers to incapacitate the host it runs on. *eg* An `HTTP` net test reads and stores an HTTP response of arbirarily large size, and a malicious web server consumes all disk on the Ooni-Probe host.
  - <a id="test-helper-dos" href="#wiki-test-helper-dos">Test Helper DOS</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-test-helper-dos) - Resource usage patterns of a test helper allow remote attackers to incapacitate the host it runs on. *eg* An `HTTP` test helper reads and stores an HTTP request of arbirarily large size, and a malicious web server consumes all disk on the test helper host. *eg* A test helper performs reverse DNS lookups based on an incoming request, and the time or other cost of the DNS lookup is larger than the initial malicious client's request; meanwhile an unlimited number of client requests are accepted and honored.
  - <a id="collector-dos" href="#wiki-collector-dos">Collector DOS</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-collector-dos) - Resource usage patterns of a collector allow remote attackers to incapacitate the host it runs on. *eg* Recording an infinitely long report fills up the disk, preventing other reporting.
  - <a id="publisher-dos" href="#wiki-publisher-dos">Publisher DOS</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-publisher-dos) - Resource usage patterns of Publisher infrastructure allow remote attackers to incapacitate that infrastructure -- *eg* Report aggregation decompresses data in reports and a malicious report contains a compression bomb, leading to DOS of space or memory in Publisher infrastructure.
  - <a id="mlab-ns-dos" href="#wiki-mlab-ns-dos">mlab-ns DOS</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-mlab-ns-dos) - Resource usage patterns of `mlab-ns` allow remote attackers to incapacitate the host it runs on. *eg* Malicious clients open and hold a large number of `TCP` connections without making a request until the `mlab-ns` host runs out of available sockets, preventing legitimate requests.

**Leveraged Attacks** <a id="leveraged-attacks"></a>

*FIXME:* Add "unintended DOS" cases - These would be DOS problems due to accident or bugs, rather than malice.

These threats involve abusing Ooni infrastructure to attack other systems.

*Note:* This includes DOS against external services, in contrast to [Direct Denial of Service](Threats#wiki-direct-denial-of-service) above.

  - <a id="ooni-probe-localhost-leveraged-attack" href="#wiki-ooni-probe-localhost-leveraged-attack">Ooni-Probe localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ooni-probe-localhost-leveraged-attack) - A vulnerability in Ooni-Probe allows a remote attacker to attack other processes on the Ooni-Probe host. *eg* A user is running a service which accepts connections only from localhost, and a malicious test input causes Ooni-Probe to reflect an attack vector to that internal third-party service.
  - <a id="ooni-probe-extra-host-leveraged-attack" href="#wiki-ooni-probe-extra-host-leveraged-attack">Ooni-Probe Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-ooni-probe-extra-host-leveraged-attack) - A vulnerability in Ooni-Probe allows a remote attacker to attack other hosts via the Ooni-Probe process. *eg* A malicious input causes Ooni-Probe to forware a remote expoit to a vulnerable third party web server.
  - <a id="oonib-localhost-leveraged-attack" href="#wiki-oonib-localhost-leveraged-attack">oonib localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-oonib-localhost-leveraged-attack) - A vulnerability in oonib allows an attacker to leverage an attack on other resources on the same virtual machine. *eg* A single VM hosts both oonib and an unrelated service, and a test helper provides a proxy service which is used to connect to the other service through `localhost`.
  - <a id="oonib-shared-hardware-leveraged-attack" href="#wiki-oonib-shared-hardware-leveraged-attack">oonib Shared Hardware Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-oonib-shared-hardware-leveraged-attack) - A vulnerability in an oonib VM allows compromise of a service on a separate VM on the same hardware. *eg* The virtualization on a hardware host insufficiently protects resources between VMs, and an oonib vulnerability allows a remote attacker to consume so many resources as to DOS the other VMs. *eg* The virtualization has a vulnerability allowing a compromised oonib vm to compromise other vms or the base OS.
  - <a id="oonib-extra-host-leveraged-attack" href="#wiki-oonib-extra-host-leveraged-attack">oonib Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-oonib-extra-host-leveraged-attack) - A vulnerability in oonib allows an attacker to leverage an attack on other hosts.
  - <a id="mlab-ns-localhost-leveraged-attack" href="#wiki-mlab-ns-localhost-leveraged-attack">mlab-ns localhost Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-mlab-ns-localhost-leveraged-attack) - A vulnerability in `mlab-ns` allows a remote attacker to compromise other processes on the same host.
  - <a id="mlab-ns-extra-host-leveraged-attack" href="#wiki-mlab-ns-extra-host-leveraged-attack">mlab-ns Extra-Host Leveraged Attack</a> [&#x5b;impact&#x5d;](Threats#wiki-impact-of-mlab-ns-extra-host-leveraged-attack) - A vulnerability in `mlab-ns` allows a remote attacker to compromise other processes on different hosts. *eg* A network vulnerability in `mlab-ns` allows a remote attacker to forward traffic to another host on the same internal network. *eg* A vulnerability in `mlab-ns` allows an attacker to supply malicious test helper or collector addresses to Ooni-Probe to leverage a DOS or other attack.


## Impacts

*FIXME:* This table is out-of-date versus the threat taxonomy above...

This table shows concisely which roles are affected by threats.  If the impact is not obvious, the [footnotes](#footnotes) below spell out special cases.

| Threat | Analyst | Backend Operator | Bystander | Developer | `mlab-ns` Operator | Probe Operator | Publisher | Reader |
|:------ |:-------:|:----------------:|:---------:|:---------:|:------------------:|:--------------:|:---------:|:------:|
| <a id="impact-of-accidentally-false-report-data"></a><a href="Threats#wiki-accidentally-false-report-data">Accidentally False Report Data</a> | ✓ |   |   |   |   | ✓ | ✓ [b](#wiki-impact-b) | ✓ |
| <a id="impact-of-accidentally-bug-elided-report-data"></a><a href="Threats#wiki-accidentally-bug-elided-report-data">Accidentally Bug-Elided Report Data</a> | ✓ |   |   |   |   | ✓ | ✓ [b](#wiki-impact-b) | ✓ |

| Threat | Analyst | Backend Operator | Bystander | Developer | `mlab-ns` Operator | Probe Operator | Publisher | Reader |
|:------ |:-------:|:----------------:|:---------:|:---------:|:------------------:|:--------------:|:---------:|:------:|
| <a id="impact-of-accidentally-false-report-data"></a>[Accidentally False Report Data](Threats#wiki-accidentally-false-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-accidentally-bug-elided-report-data"></a>[Accidentally Bug-Elided Report Data](Threats#wiki-accidentally-bug-elided-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-accidentally-operationally-elided-report-data"></a>[Accidentally Operationally-Elided Report Data](Threats#wiki-accidentally-operationally-elided-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ill-specified-report-data"></a>[Ill-Specified Report Data](Threats#wiki-ill-specified-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-bug-falsified-report-data"></a>[Maliciously Bug-Falsified Report Data](Threats#wiki-maliciously-bug-falsified-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-bug-elided-report-data"></a>[Maliciously Bug-Elided Report Data](Threats#wiki-maliciously-bug-elided-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-operationally-falsified-report-data"></a>[Maliciously Operationally-Falsified Report Data](Threats#wiki-maliciously-operationally-falsified-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-operationally-elided-report-data"></a>[Maliciously Operationally-Elided Report Data](Threats#wiki-maliciously-operationally-elided-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-network-falsified-report-data"></a>[Maliciously Network-Falsified Report Data](Threats#wiki-maliciously-network-falsified-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-network-elided-report-data"></a>[Maliciously Network-Elided Report Data](Threats#wiki-maliciously-network-elided-report-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-probe-falsified-reports"></a>[Maliciously Probe Falsified Reports](Threats#wiki-maliciously-probe-falsified-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-probe-elided-reports"></a>[Maliciously Probe Elided Reports](Threats#wiki-maliciously-probe-elided-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-collector-falsified-reports"></a>[Maliciously Collector-Falsified Reports](Threats#wiki-maliciously-collector-falsified-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-collector-elided-reports"></a>[Maliciously Collector-Elided Reports](Threats#wiki-maliciously-collector-elided-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-publisher-falsified-reports"></a>[Maliciously Publisher-Falsified Reports](Threats#wiki-maliciously-publisher-falsified-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-publisher-elided-reports"></a>[Maliciously Publisher-Elided Reports](Threats#wiki-maliciously-publisher-elided-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-analyst-falsified-reports"></a>[Maliciously Analyst-Falsified Reports](Threats#wiki-maliciously-analyst-falsified-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-maliciously-analyst-elided-reports"></a>[Maliciously Analyst-Elided Reports](Threats#wiki-maliciously-analyst-elided-reports) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-usage-exposure"></a>[Probe Operator Usage Exposure](Threats#wiki-probe-operator-usage-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-personal-exposure"></a>[Probe Operator Personal Exposure](Threats#wiki-probe-operator-personal-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-backend-operator-usage-exposure"></a>[Backend Operator Usage Exposure](Threats#wiki-backend-operator-usage-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-backend-operator-personal-exposure"></a>[Backend Operator Personal Exposure](Threats#wiki-backend-operator-personal-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-bystander-personal-exposure"></a>[Bystander Personal Exposure](Threats#wiki-bystander-personal-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-private-infrastructure-exposure"></a>[Private Infrastructure Exposure](Threats#wiki-private-infrastructure-exposure) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-illegal-data"></a>[Illegal Data](Threats#wiki-illegal-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-injection-attack-data"></a>[Injection-Attack Data](Threats#wiki-injection-attack-data) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-probe-operator-usage-exposure-from-traffic"></a>[Probe Operator Usage Exposure From Traffic](Threats#wiki-probe-operator-usage-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-usage-exposure-from-local-forensics"></a>[Probe Operator Usage Exposure From Local Forensics](Threats#wiki-probe-operator-usage-exposure-from-local-forensics) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-personal-exposure-from-traffic"></a>[Probe Operator Personal Exposure From Traffic](Threats#wiki-probe-operator-personal-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-backend-operator-usage-exposure-from-traffic"></a>[Backend Operator Usage Exposure From Traffic](Threats#wiki-backend-operator-usage-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-backend-operator-personal-exposure-from-traffic"></a>[Backend Operator Personal Exposure From Traffic](Threats#wiki-backend-operator-personal-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-bystander-personal-exposure-from-traffic"></a>[Bystander Personal Exposure From Traffic](Threats#wiki-bystander-personal-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-private-infrastructure-exposure-from-traffic"></a>[Private Infrastructure Exposure From Traffic](Threats#wiki-private-infrastructure-exposure-from-traffic) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-usage-exposure-from-correlation"></a>[Probe Operator Usage Exposure From Correlation](Threats#wiki-probe-operator-usage-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-probe-operator-personal-exposure-from-correlation"></a>[Probe Operator Personal Exposure From Correlation](Threats#wiki-probe-operator-personal-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-backend-operator-usage-exposure-from-correlation"></a>[Backend Operator Usage Exposure From Correlation](Threats#wiki-backend-operator-usage-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-backend-operator-personal-exposure-from-correlation"></a>[Backend Operator Personal Exposure From Correlation](Threats#wiki-backend-operator-personal-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-bystander-personal-exposure-from-correlation"></a>[Bystander Personal Exposure From Correlation](Threats#wiki-bystander-personal-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-private-infrastructure-exposure-from-correlation"></a>[Private Infrastructure Exposure From Correlation](Threats#wiki-private-infrastructure-exposure-from-correlation) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ooni-probe-compromise-via-net-test"></a>[Ooni-Probe Compromise via Net-Test](Threats#wiki-ooni-probe-compromise-via-net-test) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ooni-probe-compromise-via-collector"></a>[Ooni-Probe Compromise via Collector](Threats#wiki-ooni-probe-compromise-via-collector) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-oonib-compromise-via-test-helper"></a>[oonib Compromise via Test Helper](Threats#wiki-oonib-compromise-via-test-helper) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-oonib-compromise-via-collector"></a>[oonib Compromise via Collector](Threats#wiki-oonib-compromise-via-collector) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-mlab-ns-compromise-via-client"></a>[mlab-ns Compromise via client](Threats#wiki-mlab-ns-compromise-via-client) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ooni-probe-dos"></a>[Ooni-Probe DOS](Threats#wiki-ooni-probe-dos) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-test-helper-dos"></a>[Test Helper DOS](Threats#wiki-test-helper-dos) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-collector-dos"></a>[Collector DOS](Threats#wiki-collector-dos) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-publisher-dos"></a>[Publisher DOS](Threats#wiki-publisher-dos) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-mlab-ns-dos"></a>[mlab-ns DOS](Threats#wiki-mlab-ns-dos) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ooni-probe-localhost-leveraged-attack"></a>[Ooni-Probe localhost Leveraged Attack](Threats#wiki-ooni-probe-localhost-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-ooni-probe-extra-host-leveraged-attack"></a>[Ooni-Probe Extra-Host Leveraged Attack](Threats#wiki-ooni-probe-extra-host-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Developer** | **`mlab-ns` Operator** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-oonib-localhost-leveraged-attack"></a>[oonib localhost Leveraged Attack](Threats#wiki-oonib-localhost-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-oonib-shared-hardware-leveraged-attack"></a>[oonib Shared Hardware Leveraged Attack](Threats#wiki-oonib-shared-hardware-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-oonib-extra-host-leveraged-attack"></a>[oonib Extra-Host Leveraged Attack](Threats#wiki-oonib-extra-host-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-mlab-ns-localhost-leveraged-attack"></a>[mlab-ns localhost Leveraged Attack](Threats#wiki-mlab-ns-localhost-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |
| <a id="impact-of-mlab-ns-extra-host-leveraged-attack"></a>[mlab-ns Extra-Host Leveraged Attack](Threats#wiki-mlab-ns-extra-host-leveraged-attack) | ? | ? | ? | ? | ? | ? | ? | ? |


-- Out of Date below --

| Threat | Analyst | Backend Operator | Bystander | Developer | `mlab-ns` Operator | Probe Operator | Publisher | Reader |
|:------ |:-------:|:----------------:|:---------:|:---------:|:------------------:|:--------------:|:---------:|:------:|
| Incorrect data is generated by a malicious probe operator | ✓ |   |   |   |   |   | ✓ [l](#wiki-impact-l) | ✓ |
| Incorrect data is generated by a compromised probe (operator is unaware) | ✓ |   |   |   |   | ✓ | ✓ [l](#wiki-impact-l) | ✓ |
| Unauthorized deletion of data | ✓ |   |   |   |   |   | ✓ [m](#wiki-impact-m) | ✓ |
| The network detects a probe (by fingerprinting and/or identifying clients) and behaves differently to confound reports. | ✓ |   | ✓ [f](#wiki-impact-f) |   |   | ✓ | ✓ [l](#wiki-impact-l) | ✓ |
| Someone relies on or expects available tests to detect a particular kind of network interference, but they actually do not. | ✓ |   |   | ✓ [j](#wiki-impact-j) |   | ✓ | ✓ [j](#wiki-impact-j) | ✓ |
| Report data reveals personal information of the Probe Operator (other than that they have used Ooni) | ✓ [c](#wiki-impact-c) | ✓ [d](#wiki-impact-d) | ✓ | ✓ [i](#wiki-impact-i) |   | ✓ | ✓ | ✓ |
| Report data exposes the fact that someone has used Ooni probe. (See also below, about the threat of something other than stored data exposing the fact that someone has used Ooni probe.) | ✓ | ✓ [d](#wiki-impact-d) | ✓ [g](#wiki-impact-g) | ✓ [j](#wiki-impact-j) |   | ✓ | ✓ | ✓ |
| Report data exposes the fact that someone has run a Ooni backend. (See also below, about the threat of something other than stored data exposing the fact that someone has run an Ooni backend.) | ✓ | ✓ | ✓ [g](#wiki-impact-g) | ✓ [j](#wiki-impact-j) | ✓ |   | ✓ |   |
| Report data exposes personal information of others (bystanders, for example if exposed or implicated by test inputs) | ✓ [c](#wiki-impact-c) | ✓ | ✓ | ✓ |   | ✓ | ✓ | ✓ |
| Report data exposes infrastructure details on the traffic paths of the probe (exposing greater attack surface) | ✓ [a](#wiki-impact-a) | ✓ [d](#wiki-impact-d) | ✓ [g](#wiki-impact-g) | ✓ |   |   | ✓ |   |
| Report data exposes illegal data, e.g. child pornography | ✓ | ✓ [d](#wiki-impact-d) |   | ✓ |   |   | ✓ [k](#wiki-impact-k) | ✓ |
| Report data or any data on the path contains injection attacks. | ✓ | ✓ |   |   |   | ✓ | ✓ | ✓ |
| An OONI vulnerability exposes other resources on the site running Ooni backend |   | ✓ |   | ✓ |   |   |   |   |
| An OONI vulnerability exposes other resources on the site running Ooni-probe |   |   |   | ✓ |   | ✓ |   |   |
| An Ooni vulnerability exposes `mlab-ns` |   |   |   | ✓ | ✓ | ✓ |   |   |
| A test helper is abused to expose other infrastructure |   | ✓ | ✓ [e](#wiki-impact-e) | ✓ | ✓ |   |   |   |
| Ooni-probe is abused to expose other infrastructure (eg malicious inputs) |   |   | ✓ [e](#wiki-impact-e) | ✓ |   | ✓ |   | ✓ |
| DoS of Ooni client, Ooni backend server, or `mlab-ns` |   | ✓ |   [e](#wiki-impact-e) | ✓ | ✓ | ✓ |   |   |
| An attacker uses an Ooni backend to DoS others |   | ✓ | ✓ [e](#wiki-impact-e) [h](#wiki-impact-h) | ✓ |   |   |   |   |
| An attacker uses an Ooni client to DoS others, e.g. via malicious input |   | ✓ [e](#wiki-impact-e) |   | ✓ |   | ✓ |   |   |
| A test accidentally causes DoS on non-Ooni resources (origin servers, proxies, or network infrastructure) | ✓ [b](#wiki-impact-b) | ✓ | ✓ [e](#wiki-impact-e) [h](#wiki-impact-h) | ✓ |   | ✓ | ✓ | ✓ |
| Collector is DOS'd preventing access to specific data. | ✓ |   |   | ✓ |   |   | ✓ | ✓ |
| A compromised `mlab-ns` points to unintended collector or test helper endpoints | ✓ |   |   | ✓ | ✓ | ✓ |   | ✓ |
| The fact that the user is using Ooni probe could be revealed to an attacker, via "out of report" data, such as router logs, http proxy logs, etc... (See also above for the threat that stored report data could reveal that a user uses Ooni probe.) |   |   |   | ✓ |   | ✓ |   |   |
| The fact that the user is running an Ooni backend could be revealed to an attacker, via "out of report" data, such as router logs, http proxy logs, etc... (See also above for the threat that stored report data could reveal that a user runs an Ooni backend.) |   | ✓ |   | ✓ |   |   |   |   |


### Footnotes

These are potential exceptions or edgecases in the impacts above.

<a id="impact-a">a.</a> The Analyst is affected if liable for exposing Probe network infrastructure.

<a id="impact-b">b.</a> The Analyst or Publisher is affected if held liable for inaccurate data.

<a id="impact-c">c.</a> The Analyst may be affected if data synthesis causes personal information to be more exposed.

<a id="impact-d">d.</a> The Backend Operator is be affected if they are liable for improperly sanitizing data.

<a id="impact-e">e.</a> The Backend Operator or the Bystander may be affected if the target of network abuse.

<a id="impact-f">f.</a> The Bystander is affected if the different behaviour is not limited to the probe.

<a id="impact-g">g.</a> The Bystander is be affected if a censor misidentifies them as a Probe Operator.

<a id="impact-h">h.</a> The Bystander may be affected if using a DOS'd service.

<a id="impact-i">i.</a> The Developer is be affected if liable for improperly documenting Probe Operator exposure.

<a id="impact-j">j.</a> This case suggests Developers or Publishers need clearer public explanations of net tests.

<a id="impact-k">k.</a> The Publisher or Analyst may be affected if report findings contain "illegal data" in various jurisdictions.

<a id="impact-l">l.</a> The Publisher is affected if held liable for maliciously false data.

<a id="impact-m">m.</a> The Publisher is affected if held liable for maliciously incomplete data.


## TODO

- ☐ Put confidential developer contact information next to any reference to confidential disclosure.
- ☐ Ask MLab about “data publisher” liability as distinct from “data analyst” in the case of false data.  (Put this off until later.)
- ☐ Make the terminology consist “client” versus “probe”, “nameserver” versus “mlab-ns”, etc...

