**Contents**
 - [Roles](Roles#roles)
   + [What is a role?](Roles#what-is-a-role?)
   + [Role Definitions](Roles#role-definitions)
     * [Analyst](Roles#analyst)
     * [Backend operator](Roles#backend-operator)
     * [Bystanders](Roles#bystanders)
     * [Core Developer](Roles#core-developer)
     * [Net-Test Developer](Roles#net-test-developer)
     * [`mlab-ns` Operator](Roles#`mlab-ns`-operator)
     * [Probe Operator](Roles#probe-operator)
     * [Publisher](Roles#publisher)
     * [Reader](Roles#reader)
   + [TODO](Roles#todo)


# Roles

This page defines general roles associated with Ooni's development and operation.  The [[Use-Cases]], [[Threat-Model]], [[Threats]], [issue tickets](https://github.com/TheTorProject/ooni-probe/issues?page=1&state=open), and other documentation can refer to these roles for clarity and specificity.

Whenever any feature, bug, security vulnerability, or conversation refers to a role that's not on this page, please add it.

## What is a role?

A **role** represents a distinct set of behaviors and interests with respect to Ooni's operation.

Roles are abstract, and do not refer to individuals or organizations.  A particular individual or organization may have overlapping roles in their interaction with Ooni.  The division is not perfect: there may be individuals or organizations which only exhibit a subset of the behaviors or interests defined here.

## Role Definitions

This section defines roles and has details about what features and security properties each role relies on.  (*Note:* Feature and security property reliance is not complete; see [TODO](Roles#todo).)

The potential security risk for each role is represented as a column in the [Impacts](Threats#impacts) table.

### Analyst

**Behavior:** An Analyst examines Ooni data and publishes their analysis.

**Reliances:** An Analyst relies on:

 - The [Publisher](Roles#publisher) to provide accurate, complete data.
 - The [Net-Test Developer](Roles#net-test-developer) to provide accurate descriptions of test specifications.
 - The [Publisher](Roles#publisher) and [Net-Test Developer](Roles#net-test-developer) to provide report data that:
   + protects the privacy of [Probe Operator](Roles#probe-operator) and [Bystander](Roles#bystander), including both personal information as well as private network infrastructure data.
   + is free from injection attack vectors (such as [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) vectors).
   + is free from illegal data such as child pornography.

### Backend operator

**Behavior:** A Backend Operator runs `oonib` and maintains the required infrastructure to support that.

**Reliances:** *FIXME*

### Bystanders

**Behavior:** A Bystander is anyone who could be harmed or impacted by Ooni's operation.

This is distinct from all other roles.  For example, a vulnerability in `oonib` could allow an attacker to compromise a Backend Operator, but in that case the Backend Operator is not considered a Bystander.

**Reliances:** *FIXME*

### Core Developer

**Behavior:** A Core Developer develops the `ooni-probe` and `oonib` core software.

**Reliances:** *FIXME*

### Net-Test Developer

**Behavior:** A Net-Test Developer develops Net-Tests which measure specific network behavior.

This role is distinct from Core Developer because we anticipate Net-Test contributions from a large community.

**Reliances:** *FIXME*

### `mlab-ns` Operator

*FIXME:* Change this to generic "directory service operator".

**Behavior:** The `mlab-ns` Operator maintains and operates the `mlab-ns` service that links the OONI client to a server hosting OONIB.

*Note:* `mlab-ns` should not to be confused with `DNS`.

**Reliances:** *FIXME*

### Probe Operator

**Behavior:** A Probe Operator runs `ooni-probe` and typically examines test results, as well as publishing them to a collector.

**Reliances:** *FIXME*

### Publisher

*FIXME:* The Publisher publishes data from collectors.

**Behavior:** A Publisher stores and makes the collected OONI data available to the public, including Analysts.

**Reliances:** *FIXME*

### Reader

**Behavior:** A Reader accesses published Ooni data or an Analysis thereof.  An Analyst is therefore also a Reader.

**Reliances:** *FIXME*


## TODO

- ☐ @nathan-at-least - Add features and security reliance properties to each role.

