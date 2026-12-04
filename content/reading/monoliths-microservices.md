---
title: "Monoliths, microservices and the modular middle: lessons from Shopify, Segment and Prime Video"
date: 2026-12-04
summary: What three well-known engineering write-ups teach about service boundaries. Covers what microservices actually buy and cost, Conway's law, the distributed monolith, Shopify's 2.8-million-line Rails monolith and its componentization with Packwerk (and the 2024 retrospective), Segment's move from 140+ destination services back to one, Prime Video's monitoring service moving from Step Functions and Lambda to a single process with a 90% cost reduction, what these cases do and don't show, modular monolith techniques, when to extract a service, and how to migrate in either direction.
tags: case study, infrastructure
daily: true
---

For about a decade, "break the monolith into microservices" was the default advice for growing engineering organizations. Then a series of public write-ups complicated the story. In 2018 Segment explained why it had merged more than 140 microservices back into one. In 2020 Shopify described how it chose to keep a 2.8-million-line Ruby on Rails monolith and make it modular instead of splitting it up. In 2023 a Prime Video team described cutting the cost of a monitoring system by 90% by moving it from a distributed serverless design into a single process, which set off a long online argument about whether microservices had failed. None of these cases says "microservices are bad." Together they say something more useful: **how you draw boundaries in your code and how you split your deployments are separate decisions**, and the costs of distribution are easy to underestimate. This piece goes through the three cases in detail, then draws out the principles and practical techniques.

## 1. What microservices buy, and what they cost

It helps to be precise about what splitting a system into independently deployed services actually gives you. The benefits:

- **Independent deployment.** A team can ship its service without coordinating a release with every other team.
- **Independent scaling.** A CPU-heavy image service can run on different hardware, and at different scale, from a memory-heavy session service.
- **Fault isolation**, if the boundaries and failure handling are right: a crash or memory leak in one process doesn't take down the others. (The cell-based architecture reading covers this further.)
- **Technology choice** per service: language, runtime, database.
- **Ownership.** A service gives a team a clear area of responsibility, with its own on-call, dashboards and roadmap.

The costs:

- **The network.** An in-process function call takes nanoseconds and doesn't fail on its own. A remote call takes up to milliseconds, can time out, can partially succeed, and needs serialization, retries and timeouts (see the resilience patterns reading).
- **Data consistency.** Each service ideally owns its data, so operations that used to be one database transaction become distributed workflows: sagas, outboxes, eventual consistency (covered in the exactly-once and event sourcing readings).
- **Operations.** Every service needs a build, deployment pipeline, dashboards, alerts, on-call, dependency updates and security patches. With dozens or hundreds of services, this fixed cost dominates.
- **Testing and debugging.** Reproducing a bug that crosses five services is harder than stepping through one process. You need distributed tracing and contract tests.
- **Refactoring across boundaries.** Moving responsibility from one service to another means changing APIs, migrating data and coordinating deploys. Inside one codebase, it's a refactor your IDE can help with.

Martin Fowler summarized the trade-off years ago with the term **"microservice premium"**: microservices carry a cost that only pays off once a system is complex enough, and he advised starting with a monolith in most cases ("MonolithFirst").

### Conway's law

Melvin Conway observed in 1968 that organizations design systems that mirror their communication structures. The modern reading is that architecture and team structure are linked: if three teams build a compiler, you'll get a three-pass compiler. Microservices became popular partly as an **organizational** tool: give each team a service so teams can work independently. That's a legitimate reason, but it means the right number of services depends on the number and shape of teams, not just the technical design. A 10-person team running 40 services is usually paying the costs without the organizational benefit.

### The distributed monolith

The worst outcome is a **distributed monolith**: a system split into services that still have to change together, deploy together and fail together. Signs include services that share a database, chains of synchronous calls where any failure breaks the whole request, and releases that need several services deployed in a specific order. You pay all the costs of distribution and get none of the independence.

<!--diagram:modularity-quadrant-1204-->

## 2. Shopify: making the monolith modular

Shopify's core application is one of the largest Ruby on Rails codebases in the world. In a September 2020 post, "Under Deconstruction: The State of Shopify's Monolith", Philip Müller described it as **more than 2.8 million lines of Ruby code with 500,000 commits**, under continuous development since at least 2006 by hundreds of developers.

### The problem

The codebase had grown without enforced internal boundaries. Any piece of code could call any other. Shopify's analysis found a dense dependency graph: every component depended on more than half of all the other components, with many circular dependencies. A central `Shop` model touched nearly everything. The practical effects were familiar: changes had unexpected side effects, it was hard to know who owned what, and onboarding was slow.

### The decision

Shopify had already considered and largely rejected splitting the core into microservices. An earlier post, "Deconstructing the Monolith" (2019, by Kirsten Westeinde), explained their reasoning: a monolith keeps one codebase, one deployment, one test suite and no network between components, and those advantages were worth keeping. The problem wasn't that the code was deployed together; it was that the code had no boundaries. So they chose to build a **modular monolith**.

The approach:

- **Reorganize by business domain.** The code was regrouped into **37 components** in the main monolith, aligned with domains like checkout, delivery, merchandising and the online store, following domain-driven design. Each component has a **public entry point**, and the intent is that other components use only that.
- **Enforce the boundaries with tooling.** Shopify built **Packwerk**, a static analysis tool, released as open source in 2020. Each component declares the packages it depends on, and Packwerk checks constant references in Ruby code against that dependency graph. It runs in CI and rejects changes that add undeclared dependencies. Existing violations are recorded in a "todo" list so the team can work them down over time instead of fixing everything at once. At the time of the 2020 post, Packwerk ran on about a third of the components.
- **Use stronger language tooling.** Shopify adopted Sorbet, a type checker for Ruby, partly to make component interfaces explicit.
- **Extract services only for specific reasons.** The post names two examples: storefront rendering, which is read-only and needs very high throughput, and credit card vaulting, which handles sensitive data and benefits from strict isolation.

Shopify also invested in people and process: an architecture guild of around 400 members was part of spreading the practices, because, as the post put it, much of the problem was a people problem.

### The retrospective

In February 2024, Shopify engineers Gannon McGibbon and Chris Salzberg published "A Packwerk Retrospective", and it's unusually candid. Some things worked: isolating the base "Platform Essentials" package to **zero violations and zero dependencies** on the rest of the code, and then using CI to stop new dependencies being added, gave real value. Packwerk was good at "holding the line."

Other things didn't:

- **Privacy checks** (marking code as public or private to a package) fought against Rails conventions and were removed in Packwerk 3.0. The authors wrote that they had turned Packwerk into something it was never intended to be, an API design tool, when its purpose was to define and enforce a dependency graph.
- **Static analysis has blind spots.** Packwerk can't see dynamically loaded constants, routes or initializers, so a "clean" dependency graph didn't always match how the code actually ran. Isolating a package so it could boot on its own took many months and surfaced problems the tool hadn't detected.
- **Todo files grew very large.** Recording violations instead of fixing them made adoption easy but let the list keep growing as features were added.
- **Domain-based packages didn't always match how the code runs.** Grouping code by business domain didn't necessarily produce layers that could load and run independently.

The lessons the authors drew: Packwerk is "a sharp knife" that must be used with care, and **running code, more than any metric, is the best indicator of real progress**. The team even discussed removing Packwerk from the monolith. The broader point stands: modularity is hard work whether or not you split into services, and tooling that measures boundaries isn't the same as having them.

## 3. Segment: from 140+ services back to one

Segment (now part of Twilio) collects customer event data and forwards it to hundreds of analytics and marketing tools ("destinations"). In July 2018, Alexandra Noonan's post "Goodbye Microservices: From 100s of problem children to 1 superstar" described why they reversed course.

### How they got there

Originally, events for all destinations went through a single queue. When one destination was slow or failing, retries for it blocked delivery to all the others: **head-of-line blocking**. The fix was to give each destination its own queue and its own service. This solved the isolation problem and, at the start, seemed to give each destination a clean, independent codebase.

### What went wrong

As the number of destinations grew to well over 100, so did the services, reaching more than 140 at peak, each with its own repository, queue and deployment. The post describes several problems:

- **Shared libraries diverged.** Destinations used common code for things like event transformation. Updating a shared library meant testing and deploying every service that used it, so teams didn't, and different services ended up on different versions. The "shared" code was no longer shared in practice.
- **Autoscaling was hard.** Each service had a different load pattern and resource profile, so tuning autoscaling for each was, in the post's words, more art than science. Low-traffic services were especially awkward.
- **Operational load grew linearly.** The post describes three full-time engineers spending most of their time keeping the system running, and on-call pages for low-volume destinations.
- **Tests were slow and flaky.** Destination tests made real HTTP calls to partner APIs, so they failed when those APIs did, and a full run could take a very long time.

### What they built

Segment consolidated:

- **One service** containing the code for all destinations, in a **monorepo** with a single version of each dependency (around 120 dependencies were unified).
- **Centrifuge**, a new delivery system that replaced the per-destination queues and handled isolation and retries for all destinations in one place. This kept the protection against head-of-line blocking that had motivated the split.
- **Traffic Recorder**, which recorded real HTTP traffic from tests once and replayed it afterwards, so the full test suite for all destinations ran in milliseconds instead of potentially an hour.

The results reported: shared library improvements increased (from 32 to 46 in a year), one engineer could deploy in minutes, and a large shared worker pool absorbed traffic spikes, so low-volume destinations stopped paging people.

### The trade-offs they accepted

The post is explicit about what they lost. **Fault isolation is harder**: a bug that crashes one destination's code can crash the whole service, which runs thousands of processes. **In-memory caching is less effective** when spread across that many processes. **Upgrading a shared dependency** may require updating many destinations at once. Segment judged the simplicity worth these costs.

The important detail is that Segment didn't go back to the *original* design. The original problem, head-of-line blocking, was real, and they solved it with Centrifuge rather than with service boundaries. They had used **deployment boundaries to solve a queueing problem**, and once the queueing problem was solved properly, the deployment boundaries were mostly overhead.

## 4. Prime Video: when serverless orchestration became the bottleneck

In March 2023, Marcin Kolny of Prime Video's Video Quality Analysis team published "Scaling up the Prime Video audio/video monitoring service and reducing costs by 90%." The system inspects live video streams for quality defects (frozen frames, audio problems, block corruption).

### The original design

The first version was built from serverless components: **AWS Step Functions** orchestrated a set of **Lambda** functions. One component split the stream into video frames and audio buffers, which were written to **Amazon S3**; separate detector functions read them back from S3 to analyze them; results went out through SNS. It was quick to build and each part could scale independently.

### What went wrong

According to InfoQ's report of the post, the design turned out to support only around **5% of the expected load**. Two costs dominated:

- **Orchestration.** Step Functions charges per state transition, and the workflow needed several transitions **for every second** of each stream analyzed. The team also hit account limits on state transitions.
- **Intermediate storage.** Writing frames to S3 and reading them back for each detector meant a very large number of S3 requests, which were expensive and slow compared with passing data in memory.

### What they changed

The team "packed all of the components into a single process." Frames moved between the stages in memory rather than through S3, and the orchestration happened inside the process instead of through a managed workflow service. The service runs on Amazon ECS on EC2 instances. To scale beyond one machine, they run multiple copies, each handling a subset of the detectors, across ECS tasks. The reported result was a **90% reduction in infrastructure cost** along with the ability to handle the full load.

### What it does and doesn't show

The post went viral as "Amazon abandons microservices," which overstates it. It's one team's monitoring tool, not Prime Video's architecture. The original design wasn't really microservices in the team-ownership sense either; it was a **fine-grained serverless pipeline** owned by a single team. The lesson is narrower and more useful: **a high-volume data pipeline where each stage passes large amounts of data to the next is a poor fit for orchestration and storage services that charge per transition and per request.** Passing data in memory is orders of magnitude cheaper than passing it through a network service. Several prominent cloud architects pointed out afterwards that the team had done exactly what good architecture asks: build quickly with managed services, measure, and refactor when the cost and scaling characteristics became clear.

## 5. What the three cases have in common

Read together, the cases point to a few principles:

1. **Boundaries in code and boundaries in deployment are different things.** Shopify needed the first and not the second. Segment had the second without needing it. Prime Video had split a single team's pipeline into many deployed pieces with no organizational reason to.
2. **Distribution has a per-unit cost** in operations, network calls, data movement and pricing models. It grows with the number of units, and it's paid whether or not the split brings benefits.
3. **Splitting was often a proxy for solving a different problem.** Segment split to get isolation between destinations; a better queueing design gave isolation without the split. Shopify's problem was entanglement, which more services wouldn't have fixed.
4. **The right granularity changes.** All three teams made reasonable choices at the time and revisited them when the scale, team size or costs changed. That's healthy, not a failure.
5. **Measure and be honest about what you see.** Prime Video found the problem through load testing and cost analysis; Shopify's retrospective admitted the limits of its own tool.

## 6. Building a modular monolith

If you want the boundaries without the distribution costs, the techniques are well understood:

- **Organize by domain, not by layer.** Top-level folders like `billing/`, `catalog/` and `shipping/`, each with its own models, logic and tests, rather than `controllers/`, `models/` and `services/` across everything.
- **Give each module a public interface** and keep the rest private: Java modules or package-private classes, Go `internal/` packages, separate assemblies in .NET, separate crates in Rust, or packages enforced by a tool in dynamic languages (Packwerk for Ruby, import-linter for Python, dependency-cruiser or ESLint boundary rules for JavaScript, ArchUnit for Java).
- **Enforce dependency rules in CI**, not just in diagrams. Make the allowed dependency graph explicit and acyclic.
- **Separate data by module**, even in one database: separate schemas or table prefixes, with each module accessing only its own tables and going through other modules' interfaces for anything else. Shared tables are the hardest coupling to undo later.
- **Communicate through in-process events** for cross-module side effects, which makes later extraction into services (with a real message broker) much easier.
- **Make ownership explicit**, for example with CODEOWNERS files per module, so each module has a team.

A well-built modular monolith gives you most of the design benefits of microservices, keeps transactions and refactoring simple, and leaves you with clean seams if you later need to extract a service.

## 7. When to extract a service

Good reasons to make something its own deployable service:

- **Very different scaling or resource needs**, like Shopify's storefront rendering or a GPU-based model.
- **Isolation for security or compliance**, like Shopify's card vault, where you want a small, tightly audited component with its own access controls.
- **Fault isolation** for a component that's risky or unstable and shouldn't take down the core.
- **A genuinely independent team** with its own roadmap, release cycle and on-call, where coordinating deploys with the monolith is a real bottleneck.
- **Different availability or latency requirements** from the rest of the system.

Weak reasons: "microservices are best practice," a desire to use a new language, or the hope that splitting will clean up tangled code. Tangled code split across the network is still tangled, and now harder to fix.

### Migrating in either direction

Extracting services from a monolith usually follows the **strangler fig** pattern: put a routing layer in front, build the new service alongside, move one capability at a time, and retire the old code once traffic has moved. Extract a module that already has clean boundaries first. Data is the hardest part; the live migration patterns from the Stripe DocDB reading apply.

Consolidating services, as Segment did, follows the same idea in reverse: put the code into one repository, unify dependencies, run the merged service in parallel with the old ones and shift traffic gradually. Keep whatever isolation mechanisms you still need (Segment's Centrifuge) instead of assuming one process solves everything.

## Key takeaways

- Microservices buy **independent deployment, scaling, fault isolation and team ownership**; they cost **network calls, distributed data, operations, testing and harder refactoring** (Fowler's "microservice premium").
- **Conway's law**: service boundaries should follow team boundaries; many services per small team rarely pays off.
- Avoid the **distributed monolith**: services that change, deploy and fail together.
- **Shopify** (2.8M+ lines, 37 components) chose a **modular monolith** with **Packwerk** to enforce dependencies, extracting services only for specific needs. Its **2024 retrospective** found the tool useful for holding the line, but privacy checks were dropped, static analysis missed runtime dependencies, and **running code is the real measure of progress**.
- **Segment** split into **140+** destination services to avoid head-of-line blocking, then merged back into **one service and a monorepo** with **Centrifuge** for isolation and **Traffic Recorder** for fast tests, accepting weaker fault isolation.
- **Prime Video**'s monitoring tool moved from **Step Functions + Lambda + S3** (only about **5%** of target load) to a **single process on ECS/EC2**, cutting cost by **90%**. The lesson is about per-transition and per-request costs for data-heavy pipelines, not about microservices in general.
- **Code boundaries and deployment boundaries are separate decisions.** Get the boundaries right inside one deployable first, enforce them in CI, separate data by module, and extract a service when there's a concrete scaling, security, isolation or team reason.

## Discussion questions

1. Which services in your system would you merge if you could, and which part of your monolith (if you have one) would you extract? What's the concrete reason in each case?
2. Does your system have any distributed monolith symptoms: shared databases, ordered multi-service deploys, synchronous call chains?
3. Segment solved head-of-line blocking first with separate services and later with a better delivery system. What other problems do teams solve with service boundaries that have a better solution?
4. How would you enforce module boundaries in your main language, and how would you handle existing violations?
5. Prime Video's pipeline was expensive because of per-transition and per-request pricing. Where in your system could a pricing model turn a reasonable design into an expensive one?
6. Shopify's retrospective says running code is a better indicator of progress than metrics. What would "running code" mean as a measure of modularity in your codebase?

## Sources

- Philip Müller, ["Under Deconstruction: The State of Shopify's Monolith"](https://shopify.engineering/shopify-monolith), Shopify Engineering, September 2020
- Kirsten Westeinde, ["Deconstructing the Monolith: Designing Software that Maximizes Developer Productivity"](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity), Shopify Engineering, 2019
- Gannon McGibbon and Chris Salzberg, ["A Packwerk Retrospective"](https://shopify.engineering/a-packwerk-retrospective), February 2024 (originally on Rails at Scale)
- Shopify Engineering, ["Enforcing Modularity in Rails Apps with Packwerk"](https://shopify.engineering/enforcing-modularity-rails-apps-packwerk)
- Alexandra Noonan, ["Goodbye Microservices: From 100s of problem children to 1 superstar"](https://segment.com/blog/goodbye-microservices), Segment, July 2018
- Rafał Gancarz, ["Prime Video Switched from Serverless to EC2 and ECS to Save Costs"](https://www.infoq.com/news/2023/05/prime-ec2-ecs-saves-costs), InfoQ, May 2023, reporting Marcin Kolny's Prime Video Tech post (March 2023)
- Martin Fowler, "MonolithFirst" (2015) and "Microservice Premium" (2015); James Lewis and Martin Fowler, "Microservices" (2014)
- Melvin Conway, "How Do Committees Invent?", Datamation, 1968
- Sam Newman, *Monolith to Microservices* (O'Reilly, 2019), on the strangler fig pattern and data migration

*Note on verification: Shopify's codebase size, 37 components, dependency findings, Packwerk usage and service extraction examples; the Packwerk retrospective's findings and quotes; and the InfoQ summary of Prime Video's change (5% of load, single process, ECS/EC2, 90% cost reduction) were read from the linked pages today. For Segment, the first part of the post was read directly and the remaining figures (140+ services, ~120 dependencies, 32 to 46 library improvements, test-suite speed, three engineers on maintenance) came from a summary of the rest of the page, so treat the exact numbers with some care. The original Prime Video post's March 2023 date, Fowler's articles, Conway's paper, Newman's book and the commentary from cloud architects come from memory and weren't re-fetched.*
