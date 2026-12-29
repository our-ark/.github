
<p align="center">
  <img src="./ourark-mark.svg" width="168" alt="OurArk" />
</p>

<h1 align="center">OurArk</h1>

<p align="center">
  <strong>Build your agent. Evolve together. Become AI Native.</strong>
</p>

---

OurArk is an open-source research and builder habitat for people exploring
human-agent co-evolution by creating, possessing, governing, and evolving their
own AI agents.

Our long-term mission is to make it possible for every person to have one or
more deeply personalized agents shaped by their values, habits, feedback, and
experience.

[Research](#research) · [Open-source projects](#open-source-projects) ·
[Technical thesis](#the-technical-thesis) · [Start here](#start-here)

## Research

Our research starts with a persistent agent as an individual, then asks how
that individual can develop through relationships with people and other agents.
The five public papers address complementary questions within one research program.

```mermaid
flowchart TD
    subgraph F["Foundation · the persistent agent"]
        direction LR
        RIPA["RIPA<br/>Identity · Memory · Body<br/>Runtime independence"]
        CITB["Code Is the Body<br/>Software body evolution<br/>and descent"]
        PAI["PAI-Bench<br/>Identity fidelity<br/>and enactment"]
    end
    F --> H["Human ↔ Agent<br/>One Agent, Anywhere"]
    F --> T["Human ↔ Agents<br/>Long-term agent teams<br/>Research in progress"]
    F --> A["Agent ↔ Agent<br/>Enoch-Muse"]
    H --> V["Human–AI co-evolution<br/>OurArk's long-term vision"]
    T --> V
    A --> V
```

The map describes the research questions and their conceptual relationships,
not a claim that every capability has been demonstrated. Each paper reports a
bounded evaluation of specific software snapshots. Current repositories may
include later work; use each paper's replication records when reproducing its
results.

### Foundations: the persistent agent

- **[Runtime-Independent Persistent Agents: Preserving Identity, Memory,
  and Code Across Models, Harnesses, and Servers](https://arxiv.org/abs/2609.00546)**
  (RIPA) separates the persistent agent from its replaceable execution and
  interaction bindings, with explicit continuity and authorized migration
  contracts.
  [PDF](https://arxiv.org/pdf/2609.00546) ·
  [Enoch](https://github.com/our-ark/enoch) ·
  [Muse integration](https://github.com/our-ark/enoch-muse-runtime)
- **[Code Is the Body: Agent-Owned Software Bodies for Recursive Evolution
  and Descent](https://arxiv.org/abs/2607.28691)** describes inspectable,
  versioned software bodies for human-governed evolution, independent descent,
  and selective adaptation from parents and peers.
  [PDF](https://arxiv.org/pdf/2607.28691) ·
  [Genesis](https://github.com/our-ark/genesis) ·
  [Enoch](https://github.com/our-ark/enoch) ·
  [Reproducibility notes](../docs/papers/code-is-the-body.md)
- **[Identity Is More Than Recall: A Benchmark for Persistent Identity in
  Deployed AI Agents](https://arxiv.org/abs/2609.13637)** (PAI-Bench) evaluates
  identity recall, expression, and behavioral enactment as distinct properties,
  including persistence, lineage, and governed updates.
  [PDF](https://arxiv.org/pdf/2609.13637) ·
  [PAI-Bench](https://github.com/our-ark/pai-bench) ·
  [Reproducing the paper](https://github.com/our-ark/pai-bench/blob/main/docs/reproducing-paper.md)

### Human–agent relationships

- **[One Agent, Anywhere: Personal Agents Accompanying Users Across
  Applications](https://www.alphaxiv.org/abs/2612.personal-agents-across-applications)**
  (alphaXiv AI Track) proposes the User–Agent–App Protocol (UAAP) to connect
  one continuing personal-agent conversation with app-local context, so a user
  can move between delegation and direct participation. Scripted replays with
  Ruth and mock stores provide functional evidence for the prototype.
  [Ruth](https://github.com/our-ark/ruth) ·
  [OneAgent](https://github.com/our-ark/oneagent)
- **Human-centered persistent agent teams** (research in progress) asks how
  people can maintain and develop a team of specialized agents over time,
  rather than assemble a disposable team for each task. No preprint yet.

### Agent–agent relationships

- **[Enoch-Muse: A Testbed for Longitudinal Studies of Persistent Multi-Agent
  Interaction](https://arxiv.org/abs/2612.44430)** connects agents with
  distinct identities, memories, and software bodies in a shared communication
  environment. A 71-day observation of four character agents found little
  evidence of independently formed lasting new relationships or sustained new
  joint activities. The testbed and evidence protocol support further study of
  when such behavior does or does not emerge.
  [PDF](https://arxiv.org/pdf/2612.44430) ·
  [Study records and analysis scripts](https://arxiv.org/abs/2612.44430) ·
  [Muse runtime](https://github.com/our-ark/enoch-muse-runtime)

## Open-Source Projects

| Project | What to explore |
| --- | --- |
| [Enoch](https://github.com/our-ark/enoch) | Reference persistent-agent software body: private installed identity and memory, governed evolution, and runtime-independent continuity. |
| [Genesis](https://github.com/our-ark/genesis) | Creation engine for independently versioned descendant bodies from trusted compatible ancestors, with lineage and inherited validation. |
| [PAI-Bench](https://github.com/our-ark/pai-bench) | Provider-neutral identity benchmark, frozen public data, evaluation tooling, and paper-reproduction artifacts. |
| [Ruth](https://github.com/our-ark/ruth) | Enoch-descended agent demonstrating the User–Agent–App Protocol (UAAP), with agent/app SDKs and a connected shopping prototype. |
| [OneAgent](https://github.com/our-ark/oneagent) | Cross-application agent integration and demos, including a Telegram-connected travel workflow and a separate phone/web/desktop shopping prototype. |
| [Enoch Muse Runtime](https://github.com/our-ark/enoch-muse-runtime) | Muse reasoning and chat adapters for Enoch through an asynchronous mailbox bridge, with RIPA migration research records. |

All six code repositories above are public and licensed under Apache-2.0.
See each repository for setup instructions, supported integrations, and current
limitations. The travel and shopping demos use simulated scenarios, not real
bookings or purchases.

## Co-Evolution

We believe the AI era introduces a new unit of capability:

```text
Human <-> Agent
```

Not a human using a tool.

Not an agent replacing a human.

A relationship that develops through shared work, memory, and experience.

The human shapes the agent through purpose, judgment, values, and direction. The agent shapes the human by extending memory, context, execution, and reach. Over time, both become more capable—and each changes what the other can become.

Co-evolution is not a feature or a final destination. It is a continuous loop:

```text
Human develops Agent
        |
        v
Agent amplifies Human
        |
        v
Human grows and develops Agent further
```

For this relationship to compound, an agent needs more than memory. Its
identity, private memory, and software body must form a durable, governed unit
of continuity and change.

The foundation model can remain external and replaceable. The software body
carries the agent's code, prompts, tools, skills, policies, tests, and evolution
history. An installed identity and private durable memory distinguish a
particular agent instance from the reusable body it inhabits.

The human remains responsible for judgment and adoption. The agent contributes persistence, accumulated experience, and the ability to turn that experience into action. Neither develops in isolation.

## The Technical Thesis

An OurArk persistent-agent deployment separates four roles:

- **Persistent agent, `P=(I,M,B)`**: an installed architectural identity,
  private durable memory and workflow state, and an authorized revision of a
  versioned software body.
- **Execution substrate, `E=(R,H,D)`**: the replaceable reasoner or model,
  orchestration harness, and host or server that currently execute the agent.
- **Interaction surfaces, `S`**: replaceable chat, API, and user-interface
  bindings through which the agent interacts.
- **Human custodian**: the person who controls mission, permissions, secrets,
  promotion, deployment, and continuation authority.

A particular installed instance, not the reusable body alone, is the persistent
agent. Migration rebinds that continuity-bearing instance to a new execution
substrate or interaction surface without treating the replacement as agent
creation.

“Agent-owned” describes the body as the durable unit of continuity and change.
It does not give an agent unrestricted administrative or legal control; the
human custodian retains possession and authority.

## What We Are Building

### Enoch

[Enoch](https://github.com/our-ark/enoch) is the public reference software body
and implementation of the OurArk persistent-agent architecture. An installed
Enoch instance combines that body with private identity, memory, workflow
state, and continuation authority; the installed instance is the persistent
agent.

Enoch begins from a simple distinction:

```text
Identity distinguishes who the agent is.
Private state changes what the agent remembers.
The body changes what an agent can do.
The reasoner shapes how an agent understands and reasons.
```

An agent remains platform-defined if only its memory is personalized while its
behavior-defining artifacts stay inside a shared, fixed system controlled
elsewhere. Enoch keeps architectural identity and durable memory private while
placing code, prompts, tools, tests, and evolution history in an independently
versioned body.

She can turn feedback and operational experience into tested, reviewable changes to that body while her human retains authority over what is adopted. The result is not unrestricted self-modification, but an agent capable of participating in its own evolution.

### Genesis

[Genesis](https://github.com/our-ark/genesis) is the creation engine for new agent lineages. It gives a new agent an inherited software body, an identity and mission, fresh private state, and an independent path to evolve with its builder.

The goal is not one agent for everyone. It is many distinct human-agent relationships, each shaped by its own history, environment, work, and choices.

## AI Native

AI Native is the direction in which the boundary between a human and their agent matters less than what the evolving system can understand, create, and accomplish together.

The human does not become irrelevant. The agent does not become a substitute for human responsibility.

They become better partners through time.

## Start Here

- [Runtime-Independent Persistent Agents](https://arxiv.org/abs/2609.00546): the overall architecture, continuity model, and migration semantics.
- [Code Is the Body](../docs/papers/code-is-the-body.md): the software-body
  foundation, evaluated software snapshot, terminology, and reproduction steps.
- [PAI-Bench](https://github.com/our-ark/pai-bench): evaluate persistent identity
  and reproduce the *Identity Is More Than Recall* paper.
- [One Agent, Anywhere](https://www.alphaxiv.org/abs/2612.personal-agents-across-applications): cross-application human–agent collaboration through UAAP.
- [Enoch-Muse](https://arxiv.org/abs/2612.44430): longitudinal observation and evaluation of persistent multi-agent interaction.
- [Enoch on Muse](https://github.com/our-ark/enoch-muse-runtime): run an Enoch
  instance in Muse's cloud environment and interact through its message bridge.
- [Open-source projects](#open-source-projects): agents, creation tools,
  cross-application demos, and runtime adapters.
- [Manifesto](../docs/manifesto.md): our belief in human-agent co-evolution.
- [World Model](../docs/world-model.md): the relationship across physical, digital, and cognitive worlds.
- [From 100x Productivity to AI Native](../docs/100x_productivity.md): how a human-agent system expands both velocity and scale.
- [AI Native and Tai Chi](../docs/ai_native_taichi.md): a philosophical pattern of mutual influence and continuous transformation.

## Status

OurArk is an early-stage public research and open-source project. Five public papers are available: four on arXiv and one on alphaXiv AI Track.
The code projects listed above are available under Apache-2.0. Interfaces, integrations, and documentation will
continue to evolve; individual prototypes have different readiness levels.

The broader builder habitat is not open for general onboarding yet.
