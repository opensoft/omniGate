# omniGate roadmap

Status: draft

**omniGate** picks the machine for each job and shows how the job went. The program on that
machine, omniManager, picks the agent. This page is a plan. It approves nothing. The first version of the service is built and merged.
It accepts standalone tests only and can't start real work.

omniGate comes with **omniWorker**, an agent that lasts between jobs. You can bring your own
agents, use omniWorkers or mix both.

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

### Where the work stands

As of December 31, 2026:

| Stage | State |
| --- | --- |
| 0. Agree | Partly done. The rules for [omniGate's place in the Foundry](https://github.com/opensoft/openXfactory/pull/1414) are ratified and merged. The rules for [omniGate-Install](https://github.com/opensoft/openXfactory/pull/1417) are still a draft. Every repository exists. |
| 1. Ring rules | Merged in [omniGate-code](https://github.com/opensoft/omniGate-code/pull/1). Its release, 0.0.1, is prepared in a [draft](https://github.com/opensoft/omniGate-code/pull/4) and not cut yet. |
| 2. MVP | Merged in [omniGate-code](https://github.com/opensoft/omniGate-code/pull/3) and recorded in [omniGate](https://github.com/opensoft/omniGate/pull/9). The tests above pass, and so do the checks on GitHub that run them. It is a milestone and not a numbered release. |
| 3 to 8 | Not started |

Still open for stage 2:

- The code scanner fails the merged code on five security points. The
  [review record](https://github.com/opensoft/omniGate-spec/blob/main/openspec/changes/archive/2026-12-30-add-standalone-service/review/code-review.md)
  explains each one as no fault.
- Three reviewers read the code, and a fourth read the last ten corrections. Nine of them hold.
  One fault is confirmed and not fixed: after a recovery, the service asks the approval service
  which approval a job has. When that question is refused for any reason, the service takes it
  that the job has none. An approval that lost work has used can then start the job again. The
  rule is that a further attempt needs proof or a new approval.
- The same record lists seven questions for the owner before any real use.
- The tests of the service are offered to openXfactory in a
  [draft](https://github.com/opensoft/openXfactory/pull/1427), as a first draft of the service
  cases on the shared minimum test list. They are not accepted yet.

## Parts by version

Each box is one part of omniGate. The six groups stand in two rows. Each group is a column that reads from the earliest
version at the top to the latest at the bottom. The color shows the version in which it arrives: red is the
earliest, then yellow, then green, and the darkest green is the latest. A dashed border means
that the part or its version is proposed and not agreed yet.

The four boxes at v0.0.8 are the built-in services of the stage
[Works on its own](#works-on-its-own).

| Version | Stage |
| --- | --- |
| v0.0.1 | 1. Ring rules |
| v0.0.2 | 2. MVP. A milestone, not a numbered release, until the shared minimum test list has service cases. |
| v0.0.3 | 3. Install |
| v0.0.4 | 4. Simple CI |
| v0.0.5 | 5. GitHub, one repository |
| v0.0.6 | 6. Private repositories |
| v0.0.7 | 7. Harder jobs: keys |
| v0.0.8 | [Works on its own](#works-on-its-own) |
| v0.0.9 | 7. Harder jobs: Windows |
| v0.1.0 | 8. Public repositories |
| v0.2 | codeXfactory starts to build omniGate |
| v0.3 | Proposed: the four rules still to write |
| v0.4 | A. Lists and B. Three harnesses, of [agents, harnesses and models](#agents-harnesses-and-models) |
| v0.5 | C. Results and D. Picking |
| v0.6 | E. omniWorkers |
| v0.7 | Proposed: stronger isolation |
| v0.8 | Proposed: governed hosts |
| v0.9 | Proposed: inside the Foundry, with the shared formats and stand-ins |
| v0.10 | Proposed: other kinds of factory |
| v0.11 | Proposed: operator views, backup and standby |
| v1.0 | Proposed: frozen formats |

```mermaid
flowchart TB
  subgraph R1[" "]
    direction LR
    subgraph A["Deciding"]
      direction TB
      a1["Ring rules<br/>v0.0.1"]:::v1
      a2["Admission and refusals<br/>v0.0.2"]:::v2
      a3["Placement on one omniNode<br/>v0.0.2"]:::v2
      a4["Permits<br/>v0.0.2"]:::v2
      a5["Records and recovery<br/>v0.0.2"]:::v2
      a7["Check of the omniManager's choice<br/>v0.0.2"]:::v2
      a8["Own rules for who may submit a job<br/>v0.0.8"]:::v8
      a6["Urgency, limits, data location<br/>v0.3"]:::w3
      a1 ~~~ a2 ~~~ a3 ~~~ a4 ~~~ a5 ~~~ a7 ~~~ a8 ~~~ a6
    end
    subgraph B["Ways in"]
      direction TB
      b1["Caller, host, operator, decision<br/>v0.0.2"]:::v2
      b2["GitHub App and job check<br/>v0.0.5"]:::v5
      b3["Private repositories<br/>v0.0.6"]:::v6
      b4["Fork contributions<br/>v0.1.0"]:::v9
      b5["Foundry selects omniGate<br/>v0.9"]:::w8
      b1 ~~~ b2 ~~~ b3 ~~~ b4 ~~~ b5
    end
    subgraph C["Reaching machines"]
      direction TB
      c1["Stand-in launchers<br/>v0.0.2"]:::v2
      c2["Real launcher<br/>v0.0.4"]:::v4
      c3["omniManager on each omniNode:<br/>picks the omniWorker, applies the safety limits<br/>v0.0.4"]:::v4
      c4["One-job runner<br/>v0.0.5"]:::v5
      c8["Owner joins and removes an omniNode<br/>v0.0.8"]:::v8
      c5["Windows machines<br/>v0.0.9"]:::v8b
      c6["Virtual machine per job<br/>v0.1.0"]:::v9
      c7["Stronger isolation, governed hosts<br/>v0.7 to v0.8"]:::w7
      c1 ~~~ c2 ~~~ c3 ~~~ c4 ~~~ c8 ~~~ c5 ~~~ c6 ~~~ c7
    end
    A ~~~ B ~~~ C
  end
  subgraph R2[" "]
    direction LR
    subgraph D["Kinds of work"]
      direction TB
      d1["Fixed command<br/>v0.0.2"]:::v2
      d2["Jobs that need keys<br/>v0.0.7"]:::v7
      d5["Own key store<br/>v0.0.8"]:::v8
      d3["Lists of agents, harnesses and models<br/>v0.4"]:::w3
      d6["Harnesses: openBot, safeBot, dangerBot,<br/>Claude Code, Codex, Qwen Code<br/>v0.4"]:::w3
      d7["Results page, picking in steps<br/>v0.5"]:::w5
      d8["omniWorkers: coder, reviewer, tester,<br/>several copies on a node<br/>v0.6"]:::w5
      d4["Other kinds of factory<br/>v0.10"]:::w9
      d9["What a copy learned<br/>later, maybe only with a factory"]:::w10
      d1 ~~~ d2 ~~~ d5 ~~~ d3 ~~~ d6 ~~~ d7 ~~~ d8 ~~~ d4 ~~~ d9
    end
    subgraph E["Installing and running"]
      direction TB
      e1["Installer, upgrade, rollback<br/>v0.0.3"]:::v3
      e2["Container image<br/>v0.0.3"]:::v3
      e5["Own list of agent IDs and records<br/>v0.0.8"]:::v8
      e3["Operator views, backup, standby<br/>v0.11"]:::w95
      e4["Frozen formats<br/>v1.0"]:::w10
      e1 ~~~ e2 ~~~ e5 ~~~ e3 ~~~ e4
    end
    subgraph F["Proving it"]
      direction TB
      f1["Ring rule tests<br/>v0.0.1"]:::v1
      f2["Test kit and stand-ins<br/>v0.0.2"]:::v2
      f3["QA plugin, local preview<br/>v0.0.2"]:::v2
      f4["Sandbox tests<br/>v0.0.3"]:::v3
      f5["Integration tests<br/>v0.0.4"]:::v4
      f6["Factory builds omniGate<br/>v0.2"]:::w2
      f7["Shared formats and stand-ins<br/>v0.9"]:::w8
      f1 ~~~ f2 ~~~ f3 ~~~ f4 ~~~ f5 ~~~ f6 ~~~ f7
    end
    D ~~~ E ~~~ F
  end
  R1 ~~~ R2
  style R1 fill:none,stroke:none
  style R2 fill:none,stroke:none

  classDef v1 fill:#F28B82,stroke:#7a2e28,color:#1f1f1f
  classDef v2 fill:#F5A46B,stroke:#7a4a22,color:#1f1f1f
  classDef v3 fill:#F7BE5C,stroke:#7a5a1c,color:#1f1f1f
  classDef v4 fill:#F5D657,stroke:#75651a,color:#1f1f1f
  classDef v5 fill:#E3DD5C,stroke:#6a671c,color:#1f1f1f
  classDef v6 fill:#C6DB63,stroke:#56651f,color:#1f1f1f
  classDef v7 fill:#A6D36B,stroke:#456323,color:#1f1f1f
  classDef v8 fill:#84C870,stroke:#335f27,color:#1f1f1f
  classDef v8b fill:#73C271,stroke:#2b5d2a,color:#1f1f1f
  classDef v9 fill:#62BB72,stroke:#235a2e,color:#1f1f1f
  classDef w2 fill:#3F9A5A,stroke:#1c4a2a,color:#ffffff
  classDef w3 fill:#378950,stroke:#1a4226,color:#ffffff
  classDef w5 fill:#2D7443,stroke:#153820,color:#ffffff
  classDef w7 fill:#256238,stroke:#112e1a,color:#ffffff
  classDef w8 fill:#215934,stroke:#102a18,color:#ffffff
  classDef w9 fill:#1E5230,stroke:#0e2616,color:#ffffff
  classDef w95 fill:#1A492A,stroke:#0c2113,color:#ffffff
  classDef w10 fill:#164025,stroke:#0a1d11,color:#ffffff
  classDef proposed stroke-dasharray:5 4,stroke-width:2px
  class a6,b5,c2,c3,c7,d4,d9,e2,e3,e4,f3,f4,f5,f7 proposed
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

Four rules are not written yet:

- how urgent a job is
- limits that are stricter for one kind of factory
- outside actions that need approval
- where data may be processed, and special hardware

They no longer come before stage 2. The owner ratified the
[service change](https://github.com/opensoft/omniGate-spec/pull/3) on December 30, 2026, and it
answers them for standalone tests only. The first service places jobs in the order it accepted
them. It reads limits from settings and refuses a setting that would allow more than a shared
rule. It refuses a request that states an urgency, changes an outside service, or names a data
location or special hardware. Writing the four rules is proposed for v0.3.

The same change lets omniGate differ from the shared Foundry drafts, for standalone tests only.
The drafts change before any other mode, so before the real machine of stage 4.

Selecting omniGate inside the Foundry and using it for other kinds of factory continue as separate
work.

## Agents, harnesses and models

Stages A to E below have the versions v0.4 to v0.6. This part does not change the first version
or stages 0 to 8.

omniGate will manage three separate lists:

| List | What it is | Example |
| --- | --- | --- |
| **Models** | Do the thinking | GLM, Qwen |
| **Harnesses** | Run a model and give it tools. Also called executors. | openBot, safeBot, dangerBot, Claude Code, Codex, Qwen Code |
| **Agents** | Combine a role, skills, permissions and an ID with tested pairs of harness and model | A code reviewer |

An agent keeps its ID and history when its harness or model changes. It uses only pairs that it
has been tested with.

### The four parts

The product has four parts. All four belong to this product, and none of them needs a factory.

| Part | What it is |
| --- | --- |
| **omniGate** | The service. It admits a job and picks the omniNode. |
| **omniNode** | A machine that runs jobs |
| **omniManager** | The program on each omniNode. It picks the omniWorker and starts the job. |
| **omniWorker** | A persistent agent that does the work |

A job takes one path:

omniGate → one omniNode → its omniManager → one omniWorker → one harness

omniGate sends a job to one omniNode only, so that node's omniManager holds the only copy of the
job. The omniManager decides which omniWorker does it. The omniWorker then uses one of its
harnesses, such as openBot or Claude Code.

The omniManager applies the safety limits to every harness, whichever one runs. A node can offer
several to pick from, such as safeBot and dangerBot. A sandbox may come with the harness: safeBot
has one, and Claude Code has its own.

A factory that uses these parts adapts them and gives its versions its own names. Those names do
not appear here.

### omniWorker

An omniWorker is a persistent agent. omniGate ships definitions, such as a code reviewer. A
worker made from a definition has its own ID and history, and omniGate holds that identity.
Updating a definition does not erase them, and one customer's history never reaches another
customer.

A worker can be deployed to an omniNode as a copy. A copy is still the same worker and keeps its
ID. Only a fork gets a new ID. One omniNode can hold several copies of the same worker, and
another node can hold more. omniGate picks the node and does not name a copy. The omniManager on
that node picks which copy does the job, or another agent on that node.

Early releases bring nothing back from a copy: no new skills and no new memories.

### Order of work

Each stage needs the one before it. Stage A also needs stage 4 above, the first real job on a real
machine.

| Stage | Result | Finished when |
| --- | --- | --- |
| A. Lists (v0.4) | omniGate records agents, harnesses and models separately | Changing an agent's model keeps its ID and history, and an untested pair is refused |
| B. Three harnesses (v0.4) | Claude Code, Codex and Qwen Code each run a job | The same test job runs in all three, and GLM runs in Claude Code without a change to omniGate's code |
| C. Results (v0.5) | One page shows time, cost, harness, model, tools used and result | Every job appears once, and prompts and file contents are left out unless someone turns them on |
| D. Picking (v0.5) | Picking happens in steps, and none asks a person: omniGate picks the omniNode, the omniManager on that node picks the omniWorker, and the omniWorker picks its harness. The first two steps are ratified for standalone tests: omniGate checks the omniManager's choice before it releases any input. | The page gives the reason for each choice, and a job with no match waits |
| E. omniWorkers (v0.6) | A coder, a reviewer and a tester ship with omniGate | Each passes its own tests, and the reviewer uses a different model from the coder |

### Later, maybe only with a factory

**What a copy learned.** When a copy returns, it may bring new skills and memories. Rules then
decide what happens to them: consolidate them into the worker, fork the worker or purge them. In
this product those rules would be set in omniGate. Whether this comes to omniGate at all, or only
to a factory's version of it, is not decided. It is not a promised stage.

### With or without a factory

omniGate works without a factory. It always starts each job only once, limits time and spending,
isolates risky work and can stop a job. A factory can add the approvals, policies, reviews and
evidence that its field needs. It connects through settings and never needs a changed copy of
omniGate.

On its own, omniGate keeps each agent's full record. Once a factory is attached, the factory
holds the agent's official record and omniGate reads it.

Picking the agent does not replace approving the job. A job that a factory must approve still
needs that approval before omniGate places it.

### Works on its own

This stage makes the product usable with no factory service at all. It adds four simple built-in
services. They are real parts of the product, not the stand-ins of the first version's tests.

| Built-in service | What it does |
| --- | --- |
| Joining a machine | The owner approves a machine once and can remove it at any time |
| Allowing a job | The owner sets rules for who can submit which jobs |
| Agent IDs and records | omniGate keeps its own list |
| Holding keys | Keys stay in the computer's or the customer's own key store |

It is finished when this passes on a clean computer with no factory service: an owner installs
omniGate, joins a machine, sets a job rule and runs one real job with a key from their own key
store. A job outside the rule is refused, and a removed machine gets no more jobs.

When a factory is attached, its services replace these four through settings.

It is version v0.0.8: after the key jobs of stage 7 and before the Windows jobs, so that it is
done before the first outside customer tries the product. Until then, stages 4 to 7 use a
factory's services.
