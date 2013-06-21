# Threat Model

This is a work in progress. Please help improve this document if you notice unaddressed relevant security aspects.

## Process

We're developing a threat model following this process:

1. [x] Brainstorm about use cases, roles, and potential threats.
1. [x] For each threat, determine which roles are affected.  (This may reveal previously unconsidered roles.)
1. [ ] For each threat and each role affected, determine what assumption that role depends on which is violated.
1. [ ] Provide a concise description of roles, and for each describe what assumptions that role relies on.
1. [ ] Simplify use cases as much as possible, referring to the roles involved at each step, and what assumptions are relied upon.
1. [ ] Provide an architectural overview, showing the justification for each component or implementation detail in terms of the prerequisite role reliances.  One component may rely on some properties of another due to the reliance of one or more roles.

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

- **Name Server operator**

    The principal that maintains and operates the name server that links the OONI client to a server hosting OONIB

- **Bystanders**

    Anyone else who could be harmed or impacted


## To Do

- [ ] @nathan-at-least Transcribe the use cases, roles, and potential threats from other docs.
- [ ] @nathan-at-least Make github issue tickets for the tasks in this document (pending team acceptance).
- [ ] @nathan-at-least Solicit feedback on this doc.
- [ ] @nathan-at-least Continue with the process.

