# Roles

This page defines general roles associated with Ooni's development and operation.  The [[Use-Cases]], [[Threat-Model]], [[Threats]], [issue tickets](https://github.com/TheTorProject/ooni-probe/issues?page=1&state=open), and other documentation can refer to these roles for clarity and specificity.

Whenever any feature, bug, security vulnerability, or conversation refers to a role that's not on this page, please add it.

## What is a role?

A **role** represents a distinct set of behaviors and interests with respect to Ooni's operation.

Roles are abstract, and do not refer to individuals or organizations.  A particular individual or organization may have overlapping roles in their interaction with Ooni.  The division is not perfect: there may be individuals or organizations which only exhibit a subset of the behaviors or interests defined here.

## Role Definitions

This section defines roles and has details about what features and security properties each role relies on.  (*Note:* Feature and security property reliance is not complete; see [TODO](Roles#TODO).)

### Probe operator

Someone running an Ooni client and receiving real-time test results.

### Backend operator

The principal that maintains the infrastructure on which Ooni-B runs.

### Analyst

Anyone who analyzes Ooni data, one who publishes their analysis.

### Reader

Anyone who accesses published Ooni data or an analysis thereof.

### Publisher

The principal that stores and makes the collected OONI data available to the public.

### Developer

Those building OONIB and the core client for OONI-probe.

### `mlab-ns` Operator

The principal that maintains and operates the `mlab-ns` service that links the OONI client to a server hosting OONIB (Not to be confused with `DNS`).

### Bystanders

Anyone else who could be harmed or impacted by Ooni's existence.


## TODO

- ☐ @nathan-at-least - Add features and security reliance properties to each role.

