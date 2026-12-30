# omniGate roadmap

Status: draft

**omniGate** decides which worker and machine run an approved job. This page is a plan. It
approves nothing, and the omniGate service is not built yet.

## First version (MVP)

The first version is a real omniGate service with fakes around it. The caller, approvals, worker
records, launcher and machines are stand-ins. It runs without the rest of the Foundry and can't
start real work.

It is done when these pass:

- A normal job runs from start to finish.
- The same request sent twice starts one job.
- Two jobs competing for the last place start only one.
- An approval withdrawn just before the start stops the job.
- A reused, expired or wrong-machine permit is refused.
- A lost answer or a restart during a job never causes a second start.
- The same tests pass with made-up settings for three different kinds of factory.

## Order of work

| Stage | Result | Finished when |
| --- | --- | --- |
| 0. Agree | The rules for [omniGate's place in the Foundry](https://github.com/opensoft/openXfactory/pull/1414) and for [omniGate-Install](https://github.com/opensoft/openXfactory/pull/1417) are ratified, and every repository exists | A fresh checkout of each passes its checks |
| 1. Ring rules | The existing ring rule tests run from omniGate's own code | Results match the current ones |
| 2. MVP | The service works with stand-ins | The tests above pass |
| 3. Install | A client can install omniGate from a release | A clean install, an upgrade and a rollback each pass |
| 4. Simple CI | One approved test command runs on one exact commit, on one real machine, started by hand | The result is right, no keys were used and nothing is left behind |
| 5. GitHub, one repository | GitHub Actions sends one test repository's jobs through omniGate | Each job runs once, and an unapproved job never starts |
| 6. Private repositories | They move over one at a time | Each is steady before the next moves |
| 7. Harder jobs | Jobs that need keys, then Windows jobs | Each kind has its own isolation and tests |
| 8. Public repositories | Contributions from forks run on the client's own machines | One virtual machine per job passes its isolation tests |

## Parts by version

Each box is one part of omniGate. The color shows the version in which it arrives: red is the
earliest, then yellow, then green, and the darkest green is the latest. A dashed border means
that the part or its version is proposed and not agreed yet.

| Version | Stage |
| --- | --- |
| v0.0.1 | 1. Ring rules |
| v0.0.2 | 2. MVP. A milestone, not a numbered release, until the shared minimum test list has service cases. |
| v0.0.3 | 3. Install |
| v0.0.4 | 4. Simple CI |
| v0.0.5 | 5. GitHub, one repository |
| v0.0.6 | 6. Private repositories |
| v0.0.7 | 7. Harder jobs: keys |
| v0.0.8 | 7. Harder jobs: Windows |
| v0.1.0 | 8. Public repositories |
| v0.2 | codeXfactory starts to build omniGate |
| v0.3 to v1.0 | Proposed only |

```mermaid
flowchart TB
  subgraph A["Deciding"]
    direction LR
    a1["Ring rules<br/>v0.0.1"]:::v1
    a2["Admission and refusals<br/>v0.0.2"]:::v2
    a3["Placement and reservation<br/>v0.0.2"]:::v2
    a4["Permits<br/>v0.0.2"]:::v2
    a5["Records and recovery<br/>v0.0.2"]:::v2
    a6["Urgency, limits, data location<br/>v0.3"]:::w3
  end
  subgraph B["Ways in"]
    direction LR
    b1["Caller, host, operator, decision<br/>v0.0.2"]:::v2
    b2["GitHub App and job check<br/>v0.0.5"]:::v5
    b3["Private repositories<br/>v0.0.6"]:::v6
    b4["Fork contributions<br/>v0.1.0"]:::v9
    b5["Foundry selects omniGate<br/>v0.7"]:::w7
  end
  subgraph C["Reaching machines"]
    direction LR
    c1["Stand-in launchers<br/>v0.0.2"]:::v2
    c2["Real launcher<br/>v0.0.4"]:::v4
    c3["Machine-side program<br/>v0.0.4"]:::v4
    c4["One-job runner<br/>v0.0.5"]:::v5
    c5["Windows machines<br/>v0.0.8"]:::v8
    c6["Virtual machine per job<br/>v0.1.0"]:::v9
    c7["Stronger isolation, governed hosts<br/>v0.5 to v0.6"]:::w5
  end
  subgraph D["Kinds of work"]
    direction LR
    d1["Fixed command<br/>v0.0.2"]:::v2
    d2["Jobs that need keys<br/>v0.0.7"]:::v7
    d3["Agent work<br/>v0.4"]:::w3
    d4["Other kinds of factory<br/>v0.8"]:::w7
  end
  subgraph E["Installing and running"]
    direction LR
    e1["Installer, upgrade, rollback<br/>v0.0.3"]:::v3
    e2["Container image<br/>v0.0.3"]:::v3
    e3["Operator views, backup, standby<br/>v0.9"]:::w9
    e4["Frozen formats<br/>v1.0"]:::w10
  end
  subgraph F["Proving it"]
    direction LR
    f1["Ring rule tests<br/>v0.0.1"]:::v1
    f2["Test kit and stand-ins<br/>v0.0.2"]:::v2
    f3["QA plugin, local preview<br/>v0.0.2"]:::v2
    f4["Sandbox tests<br/>v0.0.3"]:::v3
    f5["Integration tests<br/>v0.0.4"]:::v4
    f6["Factory builds omniGate<br/>v0.2"]:::w2
    f7["Shared formats and stand-ins<br/>v0.7"]:::w7
  end
  A ~~~ B ~~~ C ~~~ D ~~~ E ~~~ F

  classDef v1 fill:#F28B82,stroke:#7a2e28,color:#1f1f1f
  classDef v2 fill:#F5A46B,stroke:#7a4a22,color:#1f1f1f
  classDef v3 fill:#F7BE5C,stroke:#7a5a1c,color:#1f1f1f
  classDef v4 fill:#F5D657,stroke:#75651a,color:#1f1f1f
  classDef v5 fill:#E3DD5C,stroke:#6a671c,color:#1f1f1f
  classDef v6 fill:#C6DB63,stroke:#56651f,color:#1f1f1f
  classDef v7 fill:#A6D36B,stroke:#456323,color:#1f1f1f
  classDef v8 fill:#84C870,stroke:#335f27,color:#1f1f1f
  classDef v9 fill:#62BB72,stroke:#235a2e,color:#1f1f1f
  classDef w2 fill:#3F9A5A,stroke:#1c4a2a,color:#ffffff
  classDef w3 fill:#378950,stroke:#1a4226,color:#ffffff
  classDef w5 fill:#2D7443,stroke:#153820,color:#ffffff
  classDef w7 fill:#256238,stroke:#112e1a,color:#ffffff
  classDef w9 fill:#1E5230,stroke:#0e2616,color:#ffffff
  classDef w10 fill:#164025,stroke:#0a1d11,color:#ffffff
  classDef proposed stroke-dasharray:5 4,stroke-width:2px
  class a6,b5,c2,c3,c7,d3,d4,e2,e3,e4,f3,f4,f5,f7 proposed
```

## CI keeps GitHub Actions

GitHub keeps the workflows, logs, re-runs and results. A repository opts in by changing its
`runs-on:` line. A GitHub App connects the client's organization to its factory, and omniGate
picks the machine. No machine is registered with GitHub as a standing runner. Each runner takes
one job and is removed.

GitHub decides which waiting job a new runner receives. omniGate therefore checks the job before
its first step and refuses one that it did not approve.

## What each client manages

Every client installs omniGate for itself. The installer and its templates are part of
[omniGate-code](https://github.com/opensoft/omniGate-code), so each release comes with a matching
installer that anyone can use.

Each client keeps its own values in a private install repository that it manages: machine names,
addresses, limits and connections. Keys stay in the client's key store. None of these belong in
this repository or in any other public one.

## Rules still to write

These affect the format of a job request, so they come before stage 2:

- how urgent a job is
- limits that are stricter for one kind of factory
- outside actions that need approval
- where data may be processed, and special hardware

Selecting omniGate inside the Foundry and using it for other kinds of factory continue as separate
work.
