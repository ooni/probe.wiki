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

## To Do

- [ ] @nathan-at-least Transcribe the use cases, roles, and potential threats from other docs.
- [ ] @nathan-at-least Make github issue tickets for the tasks in this document (pending team acceptance).
- [ ] @nathan-at-least Solicit feedback on this doc.
- [ ] @nathan-at-least Continue with the process.
