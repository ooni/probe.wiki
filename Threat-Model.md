# Threat Model

This is a work in progress. Please help improve this document if you notice unaddressed relevant security aspects.

## Overview

### Goals

The three primary goals of this document are:

1. To define which assumptions different users of Ooni can justifiably rely upon, depending on their particular roles, use cases, and risk tolerances;
2. For the Ooni developers and operators to decide which of these reliance relationships are technical goals for Ooni through its development; and
3. To reason about security issues such as evaluating a potential vulnerability, either post-hoc or in an anticipatory manner.

### Scope

Given the goals above, we should emphasize a few things about the scope of this document:

It will necessarily include use cases, roles, or relied upon security properties which *are not* current goals for Ooni.  We want to ensure we *first* have a clear description, and *then* decide whether or not to adopt a goal for the next Ooni release.  Conflating definition and acceptance is a common source of confusion.

Also, this document will not contain vulnerability details.  Instead, vulnerability descriptions should refer to this document and should either be confidentially disclosed to the developers or entered into issue tracking when the risk is low.

### Process

We're developing a threat model following this process:

1. ☑ Brainstorm about use cases, roles, and potential threats.
1. ☑ For each threat, determine which roles are affected.  (This may reveal previously unconsidered roles.)
1. ☐ For each threat and each role affected, determine what assumption that role depends on which is violated.
1. ☐ Provide a concise description of roles, and for each describe what assumptions that role relies on.
1. ☐ Simplify use cases as much as possible, referring to the roles involved at each step, and what assumptions are relied upon.
1. ☐ Provide an architectural overview, showing the justification for each component or implementation detail in terms of the prerequisite role reliances.  One component may rely on some properties of another due to the reliance of one or more roles.

The end result is a document which everyone can refer to when considering threats.  The focus on reliance helps clarify reasoning about potential attacks: Simply pick one or more relied upon assumptions, then determine how to violate them with the current architecture or implementation.

This will always be incomplete, so there's an ongoing process of improving this document.  New roles, use cases, reliance assumptions, or threats may pop up.  Any time an issue isn't captured here, we augment the document and proceed through the process again for the new change.

## Roles

- **Probe operator**

    Someone running an Ooni client and receiving real-time test results.

- **Backend operator**

    The principal that maintains the infrastructure on which Ooni-B runs

- **Analyst**

    Anyone who analyzes Ooni data, one who publishes their analysis

- **Reader**

    Anyone who accesses published Ooni data or an analysis thereof

- **Publisher**

    The principal that stores and makes the collected OONI data available to the public

- **Developer (of Ooni)**

    Those building OONIB and the core client for OONIprobe

- **MLab Name Server operator**

    The principal that maintains and operates the `mlab-ns` service that links the OONI client to a server hosting OONIB (Not to be confused with `DNS`)

- **Bystanders**

    Anyone else who could be harmed or impacted

## Threats

[This sorely needs to be reformatted into a table.]

[Some experiments with table layout:]

| Probe operator | Backend operator | Analyst | Reader | Publisher | Developer | mlab-ns operator | bystander | Threat |
|:--------------:|:----------------:|:-------:|:------:|:---------:|:---------:|:----------------:|:---------:|:-------|
| ✓ |   | ✓ | ✓ | ✓ |   |   |   | Accidentally false report data (incorrect due to bug in any part of system -- client, oonib, server, pipeline, data compression algorithm, etc.) |

| Probe | Backend | Analyst | Reader | Publisher | Developer | mlab-ns | bystander | Threat |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-|
| ✓ |   | ✓ | ✓ | ✓ |   |   |   | Accidentally false report data (incorrect due to bug in any part of system -- client, oonib, server, pipeline, data compression algorithm, etc.) |

| PO | BO | A | R | P | D | NS | B | Threat |
|:--:|:--:|:-:|:-:|:-:|:-:|:--:|:-:|:-------|
| ✓  |    | ✓ | ✓ | ✓ |   |    |   | Accidentally false report data (incorrect due to bug in any part of system -- client, oonib, server, pipeline, data compression algorithm, etc.) |

**
**Note: ** This is a brainstorm: the categorization is far from perfect, and there may be missing categories of threats.

**
**Bad Report Data**

  * Accidentally false report data (incorrect due to bug in any part of system -- client, oonib, server, pipeline, data compression algorithm, etc.)
    * Data is present but incorrect
    * Accidental deletion or loss of data
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable for inaccurate data)
          * Probe operator
  * Maliciously false report data (someone wants it to be wrong, and does something to make it wrong)
    * Generated by a malicious probe operator
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable for maliciously false data)
    * Generated by a compromised probe (operator is unaware)
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable for maliciously false data)
          * Probe operator
    * Unauthorized deletion of data
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable for maliciously incomplete data)
    * Confounded report data (manipulated by network infrastructure)
      * The network detects a probe (by fingerprinting and/or identifying clients) and behaves differently
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable for maliciously false data)
          * Probe operator
          * Bystanders (if the different behaviour is not limited to the probe)
      * Someone relies on or expects available tests to detect a particular kind of network interference, but they actually don't
        * **Impacted:**
          * Analyst
          * Reader
          * Publisher (if held liable - unlikely?)
          * Probe operator
          * Developer (they should have documented the limitations more clearly)
  * "Toxic" report data (which may also be false or confounded)
    * Privacy-compromising (actual and perceived)
      * Exposing personal information of the probe runner/user (other than that they have used Ooni)
        * **Impacted:**
          * Probe user
          * Publisher
          * Developer (if held liable)
          * Analyst? (if data synthesis causes personal information to be more exposed, maybe)
          * Bystanders (if the network operator misidentifies the probe user)
          * Backend operator (assuming liability in "sanitizing" data, potentially)
      * Exposing the fact that someone has used Ooni probe. (See also below, about the threat of something other than stored data exposing the fact that someone has used Ooni probe.)
        * **Impacted:**
          * Probe user
          * Publisher
          * Developer (if held liable)
          * Analyst? (if data synthesis causes the fact that they have used Ooni to be more exposed, maybe)
          * Bystanders (if the network operator misidentifies the probe user)
          * Backend operator (assuming liability in "sanitizing" data, potentially)
      * Exposing the fact that someone has run a Ooni backend. (See also below, about the threat of something other than stored data exposing the fact that someone has run an Ooni backend.)
        * **Impacted:**
          * Backend operator
          * Publisher
          * Developer (if held liable)
          * Analyst? (if data synthesis causes the fact that they have used Ooni to be more exposed, mayb
          * Bystanders (if the network operator misidentifies the probe user)
      * Exposing personal information of others (bystanders, for example if exposed or implicated by test inputs)
        * **Impacted:**
          * Bystanders
          * Probe user
          * Publisher
          * Developer
          * Analyst (if held liable for privacy-compromising data)
          * Backend operator (assuming liability in "sanitizing" data, potential)
      * Of infrastructure on the traffic paths of the probe (exposing greater attack surface)
        * **Impacted: **
          * Bystanders (users and operators of that infrastructure)
          * Publisher
          * Developer
          * Analyst (potentially, issue of liability)
          * Backend operator (assuming liability in "sanitizing" data, potential)
    * Other illegal data, e.g. child pornography
        * **Impacted:**
          * Publisher (if considered liable for "sanitizing" data)
          * Developer (if considered liable for "sanitizing" data)
          * Analyst (if considered liable for "sanitizing" data)
          * Reader
          * Backend operator (if considered liable for "sanitizing" data)
    * Malicious data (injection attacks)
        * **Impacted:**
          * Publisher
          * Analyst
          * Reader
          * Backend operator
          * Probe user

**Attacks/vulnerabilities**

  * OONI could make non-OONI assets vulnerable
    * Other resources on the site running Ooni backend
        * **Impacted:**
          * Backend operator
          * Developer (if held liable)
    * Other resources on the site running Ooni-probe
        * **Impacted:**
          * Probe user
          * Developer (if held liable)
    * MLab nameserver (distinct from DNS)
        * **Impacted:**
          * Nameserver operator
          * Developer (if held liable)
    * Other infrastructure abuse (bounce attack using a test helper)
        * **Impacted:**
          * Bystanders (targets of the abuse)
          * Backend operator
          * Developer (if held liable)
    * Other infrastructure abuse (bounce attack using Ooni-probe, e.g. via malicious input)
        * **Impacted:**
          * Bystanders (targets of the abuse)
          * Probe user
          * Developer (if held liable)
  * DoS
    * Of Ooni client, of Ooni backend server, of MLab name server
        * **Impacted:**
          * Backend operator
          * Probe user
          * Name server operator
          * Developer (if held liable)
    * An attacker uses an Ooni backend to DoS others
        * **Impacted:**
          * Bystanders that are subject to DoS
          * Bystanders using the DoS'd resources
          * Backend operator
          * Developer (if held liable)
    * An attacker uses an Ooni client to DoS others, e.g. via malicious input
        * **Impacted:**
          * Bystanders that are subject to DoS
          * Bystanders using the DoS'd resources
          * Probe operator
          * Developer (if held liable)
    * A test accidentally causes DoS on non-Ooni resources (origin servers, proxies, or network infrastructure)
        * **Impacted:**
          * Bystanders that are subject to DoS
          * Bystanders using the DoS'd resources
          * Probe user (may be subject to retribution)
          * Backend operator
          * Publisher
          * Analyst (may affect validity of results)
          * Reader
          * Developer (if held liable)
    * Data destruction (DoSing datastore to prevent access to specific data)
        * **Impacted: **
          * Analyst
          * Reader
          * Publisher
          * Developer (if held liable)
  * MLab name server could be compromised to point to malicious or unintended collectors and/or test helpers
        * **Impacted:**
          * Probe user
          * Name server operator
          * Analyst
          * Reader
          * Developer (if held liable)
  * The fact that the user is using Ooni probe could be revealed to an attacker, via "out of report" data, such as router logs, http proxy logs, etc... (See also above for the threat that stored report data could reveal that a user uses Ooni probe.)
        * **Impacted: **
          * Probe user
          * Developer (if held liable)
  * The fact that the user is running an Ooni backend could be revealed to an attacker, via "out of report" data, such as router logs, http proxy logs, etc... (See also above for the threat that stored report data could reveal that a user runs an Ooni backend.)
        * **Impacted: **
          * Backend user
          * Developer (if held liable)






## To Do

- ☐ @nathan-at-least - Transcribe the use cases, roles, and potential threats from other docs.
- ☐ @nathan-at-least - Reformat as a table.
- ☐ @nathan-at-least - Make github issue tickets for the tasks in this document (pending team acceptance).
- ☐ @nathan-at-least - Solicit feedback on this doc.
- ☐ @nathan-at-least - Continue with the process.
- ☐ Ask MLab about “data publisher” liability as distinct from “data analyst” in the case of false data.  (Put this off until later.)
- ☐ Make the terminology consist “client” versus “probe”, “nameserver” versus “mlab-ns”, etc...

