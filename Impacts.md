**Ooni** • [[Threat-Model]] • [[Roles]] • [[Use-Cases]] • [[Threats]] • **Impacts** • [[Disclosure]]
- - -

**Contents**
 - [Impacts](Impacts#impacts)
     * [Footnotes](Impacts#footnotes)


# Impacts

This table shows concisely which [[Roles]] are affected by which [[Threats]].  If the impact is not obvious, the [footnotes](Impacts#footnotes) below spell out special cases.

| Threat | [Analyst](Roles#analyst) | [Backend Operator](Roles#backend-operator) | [Bystander](Roles#bystander) | [Core Developer](Roles#core-developer) | [Directory Service Operator](Roles#directory-service-operator) | [Net-Test Developer](Roles#net-test-developer) | [Probe Operator](Roles#probe-operator) | [Publisher](Roles#publisher) | [Reader](Roles#reader) |
|:--- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| <a id="impact-of-accidentally-false-report-data"></a>[Accidentally False Report Data](Threats#wiki-accidentally-false-report-data) | ✓ |   |   |   |   |   | ✓ | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-accidentally-bug-elided-report-data"></a>[Accidentally Bug-Elided Report Data](Threats#wiki-accidentally-bug-elided-report-data) | ✓ |   |   |   |   |   | ✓ | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-accidentally-operationally-elided-report-data"></a>[Accidentally Operationally-Elided Report Data](Threats#wiki-accidentally-operationally-elided-report-data) | ✓ | ✓ |   |   |   |   |   | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-ill-specified-report-data"></a>[Ill-Specified Report Data](Threats#wiki-ill-specified-report-data) | ✓ |   |   |   |   | ✓ [R](#wiki-impact-r) | ✓ | ✓ [R](#wiki-impact-r) | ✓ |
| <a id="impact-of-maliciously-bug-falsified-report-data"></a>[Maliciously Bug-Falsified Report Data](Threats#wiki-maliciously-bug-falsified-report-data) | ✓ | ✓ |   |   |   |   |   | ✓ [B](#wiki-impact-b) | ✓ |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-bug-elided-report-data"></a>[Maliciously Bug-Elided Report Data](Threats#wiki-maliciously-bug-elided-report-data) | ✓ | ✓ |   |   |   |   |   | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-maliciously-operationally-falsified-report-data"></a>[Maliciously Operationally-Falsified Report Data](Threats#wiki-maliciously-operationally-falsified-report-data) | ✓ | ✓ |   |   |   |   |   | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-maliciously-operationally-elided-report-data"></a>[Maliciously Operationally-Elided Report Data](Threats#wiki-maliciously-operationally-elided-report-data) | ✓ | ✓ |   |   |   |   |   | ✓ [B](#wiki-impact-b) | ✓ |
| <a id="impact-of-maliciously-network-falsified-report-data"></a>[Maliciously Network-Falsified Report Data](Threats#wiki-maliciously-network-falsified-report-data) | ✓ |   | ✓ [J](#wiki-impact-j) |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-network-elided-report-data"></a>[Maliciously Network-Elided Report Data](Threats#wiki-maliciously-network-elided-report-data) | ✓ |   | ✓ [J](#wiki-impact-j) |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-probe-falsified-reports"></a>[Maliciously Probe-Falsified Reports](Threats#wiki-maliciously-probe-falsified-reports) | ✓ |   |   |   |   |   | [☠](Threats#wiki-impact-innate)  | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-probe-elided-reports"></a>[Maliciously Probe Elided Reports](Threats#wiki-maliciously-probe-elided-reports) | ✓ |   |   |   |   |   | [☠](Threats#wiki-impact-innate)  | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-collector-falsified-reports"></a>[Maliciously Collector-Falsified Reports](Threats#wiki-maliciously-collector-falsified-reports) | ✓ | [☠](Threats#wiki-impact-innate) |   |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-collector-elided-reports"></a>[Maliciously Collector-Elided Reports](Threats#wiki-maliciously-collector-elided-reports) | ✓ | [☠](Threats#wiki-impact-innate) |   |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-publisher-falsified-reports"></a>[Maliciously Publisher-Falsified Reports](Threats#wiki-maliciously-publisher-falsified-reports) | ✓ | ✓ |   |   |   |   | ✓ | [☠](Threats#wiki-impact-innate) | ✓ |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-maliciously-publisher-elided-reports"></a>[Maliciously Publisher-Elided Reports](Threats#wiki-maliciously-publisher-elided-reports) | ✓ | ✓ |   |   |   |   | ✓ | [☠](Threats#wiki-impact-innate) | ✓ |
| <a id="impact-of-maliciously-analyst-falsified-reports"></a>[Maliciously Analyst-Falsified Reports](Threats#wiki-maliciously-analyst-falsified-reports) | [☠](Threats#wiki-impact-innate) |   |   |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-maliciously-analyst-elided-reports"></a>[Maliciously Analyst-Elided Reports](Threats#wiki-maliciously-analyst-elided-reports) | [☠](Threats#wiki-impact-innate) |   |   |   |   |   | ✓ | ✓ [T](#wiki-impact-t) | ✓ |
| <a id="impact-of-probe-operator-usage-exposure"></a>[Probe Operator Usage Exposure](Threats#wiki-probe-operator-usage-exposure) | ✓ [C](#wiki-impact-c) |   |   |   |   |   | ✓ | ✓ [C](#wiki-impact-c) |   |
| <a id="impact-of-probe-operator-personal-exposure"></a>[Probe Operator Personal Exposure](Threats#wiki-probe-operator-personal-exposure) | ✓ [C](#wiki-impact-c) |   |   |   |   |   | ✓ | ✓ [C](#wiki-impact-c) |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-backend-operator-usage-exposure"></a>[Backend Operator Usage Exposure](Threats#wiki-backend-operator-usage-exposure) | ✓ [C](#wiki-impact-c) | ✓ |   |   |   |   |   | ✓ [C](#wiki-impact-c) |   |
| <a id="impact-of-backend-operator-personal-exposure"></a>[Backend Operator Personal Exposure](Threats#wiki-backend-operator-personal-exposure) | ✓ [C](#wiki-impact-c) | ✓ |   |   |   |   |   | ✓ [C](#wiki-impact-c) |   |
| <a id="impact-of-bystander-personal-exposure"></a>[Bystander Personal Exposure](Threats#wiki-bystander-personal-exposure) | ✓ [C](#wiki-impact-c) |   | ✓ |   |   |   |   | ✓ [C](#wiki-impact-c) |   |
| <a id="impact-of-private-infrastructure-exposure"></a>[Private Infrastructure Exposure](Threats#wiki-private-infrastructure-exposure) | ✓ [A](#wiki-impact-a) | ✓ [G](#wiki-impact-g) | ✓ [K](#wiki-impact-k) | ✓ |   | ✓ |   | ✓ |   |
| <a id="impact-of-illegal-data"></a>[Illegal Data](Threats#wiki-illegal-data) | ✓ | ✓ [G](#wiki-impact-g) |   |   |   | ✓ |   | ✓ [S](#wiki-impact-s) | ✓ |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-injection-attack-data"></a>[Injection-Attack Data](Threats#wiki-injection-attack-data) | ✓ | ✓ |   |   |   |   | ✓ | ✓ | ✓ |
| <a id="impact-of-probe-operator-usage-exposure-from-traffic"></a>[Probe Operator Usage Exposure From Traffic](Threats#wiki-probe-operator-usage-exposure-from-traffic) |   |   |   |   |   | ✓ [Q](#wiki-impact-q) | ✓ |   |   |
| <a id="impact-of-probe-operator-usage-exposure-from-local-forensics"></a>[Probe Operator Usage Exposure From Local Forensics](Threats#wiki-probe-operator-usage-exposure-from-local-forensics) |   |   |   | ✓ [O](#wiki-impact-o) |   |   | ✓ |   |   |
| <a id="impact-of-probe-operator-personal-exposure-from-traffic"></a>[Probe Operator Personal Exposure From Traffic](Threats#wiki-probe-operator-personal-exposure-from-traffic) |   |   |   |   |   | ✓ [Q](#wiki-impact-q) | ✓ |   |   |
| <a id="impact-of-backend-operator-usage-exposure-from-traffic"></a>[Backend Operator Usage Exposure From Traffic](Threats#wiki-backend-operator-usage-exposure-from-traffic) |   | ✓ |   | ✓ [P](#wiki-impact-p) |   |   |   |   |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-backend-operator-personal-exposure-from-traffic"></a>[Backend Operator Personal Exposure From Traffic](Threats#wiki-backend-operator-personal-exposure-from-traffic) |   | ✓ |   | ✓ [P](#wiki-impact-p) |   |   |   |   |   |
| <a id="impact-of-bystander-personal-exposure-from-traffic"></a>[Bystander Personal Exposure From Traffic](Threats#wiki-bystander-personal-exposure-from-traffic) |   |   | ✓ |   |   | ✓ | ✓ [E](#wiki-impact-e) |   |   |
| <a id="impact-of-private-infrastructure-exposure-from-traffic"></a>[Private Infrastructure Exposure From Traffic](Threats#wiki-private-infrastructure-exposure-from-traffic) |   | ✓ | ✓ |   | ✓ | ✓ [Q](#wiki-impact-q) | ✓ |   |   |
| <a id="impact-of-injection-attacks-through-traffic-data"></a>[Injection Attacks Through Traffic Data](Threats#wiki-injection-attacks-through-traffic-data) |   | ✓ | ✓ |   |   |   | ✓ |   |   |
| <a id="impact-of-probe-operator-usage-exposure-from-correlation"></a>[Probe Operator Usage Exposure From Correlation](Threats#wiki-probe-operator-usage-exposure-from-correlation) | ✓ | ✓ [G](#wiki-impact-g) | ✓ [K](#wiki-impact-k) | ✓ |   | ✓ | ✓ | ✓ | ✓ |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-probe-operator-personal-exposure-from-correlation"></a>[Probe Operator Personal Exposure From Correlation](Threats#wiki-probe-operator-personal-exposure-from-correlation) | ✓ [D](#wiki-impact-d) | ✓ [G](#wiki-impact-g) | ✓ | ✓ |   | ✓ [Q](#wiki-impact-q) | ✓ | ✓ | ✓ |
| <a id="impact-of-backend-operator-usage-exposure-from-correlation"></a>[Backend Operator Usage Exposure From Correlation](Threats#wiki-backend-operator-usage-exposure-from-correlation) | ✓ | ✓ | ✓ [K](#wiki-impact-k) | ✓ | ✓ |   |   | ✓ |   |
| <a id="impact-of-backend-operator-personal-exposure-from-correlation"></a>[Backend Operator Personal Exposure From Correlation](Threats#wiki-backend-operator-personal-exposure-from-correlation) | ✓ | ✓ | ✓ [K](#wiki-impact-k) | ✓ | ✓ |   |   | ✓ |   |
| <a id="impact-of-bystander-personal-exposure-from-correlation"></a>[Bystander Personal Exposure From Correlation](Threats#wiki-bystander-personal-exposure-from-correlation) | ✓ [D](#wiki-impact-d) | ✓ | ✓ | ✓ |   | ✓ [Q](#wiki-impact-q) | ✓ | ✓ | ✓ |
| <a id="impact-of-private-infrastructure-exposure-from-correlation"></a>[Private Infrastructure Exposure From Correlation](Threats#wiki-private-infrastructure-exposure-from-correlation) |   | ✓ | ✓ | ✓ | ✓ | ✓ [Q](#wiki-impact-q) | ✓ |   |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-ooni-probe-compromise-via-net-test"></a>[Ooni-Probe Compromise via Net-Test](Threats#wiki-ooni-probe-compromise-via-net-test) |   |   |   |   |   |   | ✓ |   |   |
| <a id="impact-of-ooni-probe-compromise-via-collector"></a>[Ooni-Probe Compromise via Collector](Threats#wiki-ooni-probe-compromise-via-collector) |   | [☠](Threats#wiki-impact-innate) |   |   |   |   | ✓ |   |   |
| <a id="impact-of-oonib-compromise-via-test-helper"></a>[oonib Compromise via Test Helper](Threats#wiki-oonib-compromise-via-test-helper) |   | ✓ |   |   |   |   |   |   |   |
| <a id="impact-of-oonib-compromise-via-collector"></a>[oonib Compromise via Collector](Threats#wiki-oonib-compromise-via-collector) |   | ✓ |   |   |   |   |   |   |   |
| <a id="impact-of-mlab-ns-compromise-via-client"></a>[`mlab-ns` Compromise via client](Threats#wiki-mlab-ns-compromise-via-client) |   |   | ✓ [L](#wiki-impact-l) |   | ✓ |   |   |   |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-ooni-probe-dos"></a>[Ooni-Probe DOS](Threats#wiki-ooni-probe-dos) |   |   |   |   |   |   | ✓ |   |   |
| <a id="impact-of-test-helper-dos"></a>[Test Helper DOS](Threats#wiki-test-helper-dos) |   | ✓ |   |   |   |   |   |   |   |
| <a id="impact-of-collector-dos"></a>[Collector DOS](Threats#wiki-collector-dos) | ✓ | ✓ |   |   |   |   |   | ✓ |   |
| <a id="impact-of-publisher-dos"></a>[Publisher DOS](Threats#wiki-publisher-dos) | ✓ |   |   |   |   |   |   | ✓ |   |
| <a id="impact-of-mlab-ns-dos"></a>[`mlab-ns` DOS](Threats#wiki-mlab-ns-dos) | ✓ |   | ✓ [L](#wiki-impact-l)  |   | ✓ |   |   | ✓ |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-ooni-probe-localhost-leveraged-attack"></a>[Ooni-Probe localhost Leveraged Attack](Threats#wiki-ooni-probe-localhost-leveraged-attack) |   |   |   | ✓ |   | ✓ | ✓ |   |   |
| <a id="impact-of-ooni-probe-extra-host-leveraged-attack"></a>[Ooni-Probe Extra-Host Leveraged Attack](Threats#wiki-ooni-probe-extra-host-leveraged-attack) |   | ✓ [I](#wiki-impact-i) |   | ✓ |   | ✓ | ✓ |   |   |
| <a id="impact-of-oonib-localhost-leveraged-attack"></a>[oonib localhost Leveraged Attack](Threats#wiki-oonib-localhost-leveraged-attack) |   | ✓ |   | ✓ |   |   |   |   |   |
| <a id="impact-of-oonib-shared-hardware-leveraged-attack"></a>[oonib Shared Hardware Leveraged Attack](Threats#wiki-oonib-shared-hardware-leveraged-attack) |   | ✓ | ✓ [L](#wiki-impact-l) | ✓ |   |   |   |   |   |
| <a id="impact-of-oonib-extra-host-leveraged-attack"></a>[oonib Extra-Host Leveraged Attack](Threats#wiki-oonib-extra-host-leveraged-attack) |   | ✓ | ✓ [I](#wiki-impact-i) [M](#wiki-impact-m) | ✓ |   |   |   |   |   |
| **Threat** | **Analyst** | **Backend Operator** | **Bystander** | **Core Developer** | **Directory Service Operator** | **Net-Test Developer** | **Probe Operator** | **Publisher** | **Reader** |
| <a id="impact-of-mlab-ns-localhost-leveraged-attack"></a>[`mlab-ns` localhost Leveraged Attack](Threats#wiki-mlab-ns-localhost-leveraged-attack) |   |   | ✓ [L](#wiki-impact-l) |   | ✓ |   |   |   |   |
| <a id="impact-of-mlab-ns-extra-host-leveraged-attack"></a>[`mlab-ns` Extra-Host Leveraged Attack](Threats#wiki-mlab-ns-extra-host-leveraged-attack) |   |   | ✓ [L](#wiki-impact-l) |   | ✓ |   |   |   |   |
| <a id="impact-of-unintentional-dos"></a>[Unintentional DOS](Threats#wiki-unintentional-dos) |   | ✓ [H](#wiki-impact-h) | ✓ [M](#wiki-impact-m) [N](#wiki-impact-n) |   |   | ✓ [Q](#wiki-impact-q) | ✓ [F](#wiki-impact-f) |   |   |


### Footnotes

These are potential exceptions or edgecases in the impacts above.

 - <a id="impact-innate">☠.</a> The given role is operated by a malicious inside attacker in these cases.
 - <a id="impact-a">A.</a> The Analyst is affected if liable for exposing Probe network infrastructure.
 - <a id="impact-b">B.</a> The Analyst or Publisher is affected if held liable for inaccurate data.
 - <a id="impact-c">C.</a> Analyst or Publisher is affected if held liable for exposing personal information
 - <a id="impact-d">D.</a> The Analyst may be affected if data synthesis causes personal information to be more exposed.
 - <a id="impact-e">E.</a> The Probe Operator may be liable for selecting inputs which expose bystander personal details.
 - <a id="impact-f">F.</a> The Probe Operator is affected if liable for initiating traffic seen as malicious or negligent.
 - <a id="impact-g">G.</a> The Backend Operator is affected if they are liable for improperly sanitizing data.
 - <a id="impact-h">H.</a> The Backend Operator is affected if liable for initiating traffic seen as malicious or negligent.
 - <a id="impact-i">I.</a> The Backend Operator or the Bystander may be affected if the target of network abuse.
 - <a id="impact-j">J.</a> The Bystander is affected if the different behaviour is not limited to the probe.
 - <a id="impact-k">K.</a> The Bystander is affected if a censor misidentifies them as a Probe Operator.
 - <a id="impact-l">L.</a> In the particular case of MLab deployment, Bystanders may include other MLab experiments.
 - <a id="impact-m">M.</a> The Bystander may be affected if using a DOS'd service.
 - <a id="impact-n">N.</a> The Bystander may be affected if operating a DOS'd service.
 - <a id="impact-o">O.</a> The Core Developer is affected if Probe Operators misunderstand forensics risks.
 - <a id="impact-p">P.</a> The Core Developer is affected if liable for improperly documenting test helper risks.
 - <a id="impact-q">Q.</a> The Net-Test Developer is affected if liable for improperly documenting test risks.
 - <a id="impact-r">R.</a> This case suggests Net-Test Developers or Publishers need clearer public explanations of net tests.
 - <a id="impact-s">S.</a> The Publisher or Analyst may be affected if report findings contain "illegal data" in various jurisdictions.
 - <a id="impact-t">T.</a> The Publisher is affected if held liable for maliciously false data.
 - <a id="impact-u">U.</a> The Publisher is affected if held liable for maliciously incomplete data.
