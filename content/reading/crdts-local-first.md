---
title: "CRDTs and local-first software: merging edits without a referee"
date: 2026-12-09
summary: How collaborative apps let several people edit the same data at once, even offline, and still end up agreeing. Covers why concurrent edits conflict, last-writer-wins and operational transformation, strong eventual consistency, state-based versus operation-based CRDTs, counters, registers, sets and maps, sequence CRDTs for text (RGA, Yjs, Automerge, Fugue), the cost of metadata and tombstones, how Figma took the ideas and kept a central server, the local-first ideals from Ink and Switch, and how to choose between a CRDT, a server-authoritative sync engine and plain locking.
tags: distributed systems, databases
daily: true
---

Two people open the same document on a train. Neither has signal. One renames a heading, the other adds a paragraph under it, and both close their laptops. An hour later both devices reconnect. What should the document say? A traditional database answers this by refusing to let it happen: one writer holds a lock, or one transaction aborts. Collaborative apps cannot refuse, because the whole point is that people keep working while disconnected or while someone else is typing in the same place. **Conflict-free replicated data types (CRDTs)** are the family of data structures designed for this: every replica accepts writes locally, replicas exchange changes in any order, and any two replicas that have seen the same set of changes are guaranteed to be in the same state, with no coordination and no conflict-resolution step a human has to perform. This reading explains how they work, what they cost, and why some of the best-known collaborative products (Figma among them) borrowed the ideas but did not use a pure CRDT.

## 1. Why concurrent edits conflict

Start with the simplest replicated value: a single field, say a document title, stored on two devices. Each device can change it while offline. When they reconnect you have two different values and no obvious winner.

The classic answers are:

- **Lock first.** Only one device may edit at a time. Correct, but it fails the offline case completely and feels slow even online, because every edit waits for a round trip.
- **Last writer wins (LWW).** Attach a timestamp to each write and keep the newest. Simple and convergent, but it silently throws away the other person's work, and "newest" depends on clocks that may be wrong. For a single title this is often fine. For a shopping cart or a counter it is a bug: if two devices each add an item and you keep only the newer cart, one item vanishes.
- **Keep both and ask.** Store "siblings" and make the application or the user resolve them. Amazon's Dynamo did this with vector clocks, and its 2007 paper is candid that merging shopping-cart siblings by union meant deleted items could reappear. Pushing conflicts to application code works, but every developer then has to write a correct merge function for every type, and most do not.

For text, the problem gets worse because edits refer to positions. If the document is "abc" and Alice inserts "X" at index 1 while Bob deletes index 2, then replaying Bob's delete after Alice's insert deletes the wrong character, since Alice's insert shifted everything to the right.

**Operational transformation (OT)**, introduced by Ellis and Gibbs in 1989, fixes this by transforming each incoming operation against the concurrent operations already applied: Bob's "delete index 2" becomes "delete index 3" once Alice's insert is known. Google Docs and the older Google Wave are built on OT, and it works well in practice. Its weakness is that correct transformation functions are notoriously hard to get right when operations can arrive in arbitrary orders from many peers. Several published OT algorithms were later shown to diverge in edge cases. Production OT systems sidestep the hard part by routing every operation through a **central server** that decides a single order (the Jupiter approach from 1995), so each client only ever transforms against one server stream. That is a fine design, but it means the server is required for collaboration and offline edits must be rebased when you reconnect.

CRDTs take a different route. Instead of transforming operations after the fact, they design the data type so that concurrent operations **commute**: applying them in any order gives the same result. There is then nothing to transform and nobody needs to decide an order.

## 2. Strong eventual consistency

Plain **eventual consistency** says that if writes stop, replicas eventually converge. It says nothing about how, and in practice it often hides a conflict-resolution step that can lose data or need manual help.

Shapiro, Preguiça, Baquero and Zawirski formalised a stronger property in their 2011 paper "Conflict-free Replicated Data Types": **strong eventual consistency (SEC)**. A system has SEC if:

1. **Eventual delivery.** Every update delivered at one correct replica is eventually delivered at every correct replica.
2. **Strong convergence.** Any two replicas that have delivered the **same set** of updates are in the **same state**, immediately, regardless of the order they received them.

The second point is the important one. Convergence is not something that happens later after a background reconciliation; it follows directly from the set of updates seen. There is no rollback, no consensus, and no "conflict" object to resolve. A replica can apply a local write instantly, show it to the user, and know that when the other replicas see it they will agree.

What SEC does **not** give you is any guarantee that the converged state is what a human meant. It guarantees agreement, not intent. If Alice sets the title to "Plan" and Bob concurrently sets it to "Draft", a CRDT will make both devices agree, but it still has to pick one (or keep both), and that choice is a design decision baked into the type. Much of the craft of CRDTs is choosing merge semantics that surprise users least.

SEC also does not give you invariants that span replicas. "The account balance never goes below zero" cannot be enforced by merging, because two replicas can each withdraw the last 100 locally and the merge has no way to undo either. Anything that needs a global check needs coordination somewhere, which is a recurring theme below.

## 3. State-based and operation-based CRDTs

There are two ways to build a CRDT, and they put the burden in different places.

### State-based (convergent, CvRDT)

Each replica holds a full state. Periodically it sends that state (or a summary) to other replicas, which **merge** it into their own. Convergence holds if the states form a **join-semilattice** and merge computes the least upper bound. In plain terms, merge must be:

- **Commutative:** merge(a, b) = merge(b, a), so the order of exchange does not matter.
- **Associative:** merge(merge(a, b), c) = merge(a, merge(b, c)), so grouping does not matter.
- **Idempotent:** merge(a, a) = a, so receiving the same state twice is harmless.

And every local update must only move the state "upward" in that order. Those three properties are exactly what an unreliable network needs: messages can be reordered, batched, or duplicated, and the result is still the same. You can gossip states over any transport, including a USB stick.

The cost is size. Shipping a full state on every sync is wasteful when the state is large and the change is small. **Delta-state CRDTs** (Almeida, Shoker and Baquero) fix most of this by shipping only the part of the state that changed, which is itself a valid state and merges the same way.

### Operation-based (commutative, CmRDT)

Each replica broadcasts the **operations** it performs ("add 4 to the counter", "insert X after element 17"). Other replicas apply them. Convergence holds if concurrent operations commute. Messages are small, but the transport has to do more work: operation-based CRDTs typically assume **reliable causal delivery**, meaning every operation is delivered exactly once to every replica and never before the operations it depends on. An "increment" delivered twice double-counts, and a "delete element 17" delivered before "insert element 17" refers to nothing.

The two styles are equivalent in expressive power (the 2011 paper shows each can emulate the other), so the choice is practical. State-based is easier when the network is unreliable or peers sync rarely. Operation-based is easier when you already have a log with exactly-once, causally ordered delivery, such as a server that stamps and relays every change. Most production libraries mix the two: they exchange compact operation logs but can also compute "what do you have that I don't" and ship the difference, which looks a lot like delta-state sync.

## 4. The basic building blocks

The easiest way to understand CRDTs is through the small types everything else is built from.

<!--diagram:gcounter-merge-1209-->

### Counters

A naive counter replicated with LWW loses increments: two replicas at 5 each add 1, both write 6, and the merge keeps 6. A **G-Counter** (grow-only counter) avoids this by keeping one slot **per replica**. Replica A only ever increments A's slot. The value is the sum of all slots, and merge takes the **maximum of each slot**. Because each slot has a single writer, the max per slot is always the latest value of that slot, and max is commutative, associative and idempotent. The diagram above walks through it: A adds 4, B adds 1, and the merged state sums to 10 no matter which side syncs first or how many times.

A **PN-Counter** supports decrements by keeping two G-Counters, one for increments and one for decrements, and reporting the difference. Note the price already: the state grows with the number of replicas that have ever written, not with the value. That is fine for a handful of servers and less fine for millions of browser tabs, each of which is a "replica".

### Registers

A register holds a single value. There are two standard choices:

- **LWW-Register:** each write carries a timestamp, and merge keeps the larger one, breaking ties by replica id. It converges, and it is what most systems mean by "last writer wins". Timestamps are usually logical or hybrid clocks rather than wall time, so a replica with a fast clock cannot win forever.
- **Multi-Value Register (MV-Register):** each write carries a version vector. Merge keeps every value that is not causally overwritten by another. If two writes were concurrent, the register holds both, and the application decides how to show them. This is Dynamo's "siblings" in CRDT form.

LWW is right when losing a concurrent write is acceptable and the field is small, such as a colour, a title, or a toggle. MV is right when losing data would hurt, at the cost of exposing conflicts to the UI.

### Sets

Sets are where merge semantics get interesting, because "add" and "remove" do not commute: is an element present if one replica added it while another removed it?

- **G-Set:** add only, merge is union. Trivial and often enough (a set of seen message ids, for example).
- **2P-Set:** two G-Sets, one for adds and one for removes (tombstones). An element is present if it is in the add set and not in the remove set. Once removed, it can never be added back, which surprises users.
- **OR-Set (observed-remove set):** each add creates a unique tag. A remove only deletes the tags that replica has **observed**. A concurrent add creates a tag the remover never saw, so the element survives. This gives **add-wins** semantics, which matches intuition for things like "items in my cart": if you removed milk on your phone while your partner added milk on theirs, you probably want milk. Remove-wins variants exist for cases where the opposite is safer, such as revoking access.

### Maps and JSON documents

Compose these and you get a **map** whose keys hold other CRDTs: a register for each scalar field, a counter for likes, a set for tags, a nested map for sub-objects. Riak's data types and Redis Enterprise's Active-Active databases both expose counters, sets and maps built this way. Automerge and Yjs go further and give you a full JSON-like document of maps, lists and text, where every nested piece is a CRDT.

Maps raise their own questions. If Alice deletes a key while Bob concurrently edits a field inside it, does the key come back? Most libraries say yes (an update to a nested value revives the key), because the alternative silently drops Bob's work.

## 5. Text and lists: sequence CRDTs

Collaborative text is the case everyone cares about and the hardest one. The core trick is to stop addressing characters by **index**, which shifts under concurrent edits, and instead give every inserted character a **unique, stable identifier** that never changes.

A typical identifier is a pair (replica id, counter): Alice's 17th insert is (alice, 17). An insert operation then says "insert 'X' with id (alice, 18) immediately after the element with id (bob, 4)". Because ids never change, the operation means the same thing on every replica no matter what else has been inserted nearby. Deletes mark an id as deleted rather than removing it, so later operations that reference it still make sense. Those marked elements are **tombstones**.

The interesting design question is what to do when two replicas insert at the **same position** concurrently. Both say "insert after (bob, 4)". The algorithm needs a deterministic rule to order them so every replica produces the same text. Several families have been proposed:

- **WOOT** (2006) was one of the first; it stores links to both neighbours and is correct but slow.
- **Logoot, LSEQ, Treedoc** generate dense positional identifiers (think fractional indexes between existing ones) so order can be computed by comparing ids alone.
- **RGA** (Replicated Growable Array, Roh et al., 2011) inserts after a reference element and orders concurrent siblings by timestamp. It is simple and fast and underlies Automerge's text type.
- **YATA**, the algorithm behind **Yjs**, stores both left and right origins for each insert and has an integration rule that keeps concurrent runs of text together.
- **Fugue** (Weidner and Kleppmann, 2023) was designed specifically to avoid **interleaving**.

Interleaving deserves a sentence of its own. If Alice types "Hello" and Bob concurrently types "World" at the same spot, some algorithms can produce "HWeolrllod" because each character is ordered independently. Kleppmann and colleagues documented this "interleaving anomaly" in 2019 and showed several well-known algorithms suffer from it in some cases. Modern algorithms keep each person's run of characters together, so the result is "HelloWorld" or "WorldHello", which a human can fix in one keystroke.

Real editors also need **rich text**: bold, links and comments are ranges that must survive concurrent edits to their endpoints. The Peritext work from Ink and Switch (2022) is a good reference for how to model formatting spans as CRDTs so that, for example, text typed at the end of a bold word becomes bold the way users expect.

Finally, **moving** things is hard. A list CRDT can only express move as delete-plus-insert, so two people moving the same item duplicates it. Trees are worse because concurrent moves can create cycles (A becomes a child of B while B becomes a child of A). Kleppmann and colleagues published a "highly-available move operation for replicated trees" (2021) that resolves this by undoing and redoing moves in timestamp order and skipping any move that would create a cycle. Keep this in mind for section 7, because Figma hit exactly this problem.

## 6. What CRDTs cost: metadata, tombstones and history

CRDTs pay for coordination-free merging with **metadata**, and naive implementations pay a lot.

- **Per-character overhead.** If every character carries a (replica, counter) id, a left origin and maybe a right origin, a 100 KB document could carry many times its size in metadata. Early implementations were indeed tens or hundreds of times larger than the text and correspondingly slow.
- **Tombstones.** Deleted elements must stay so that late operations referencing them still apply. A document that has been heavily edited can be mostly tombstones.
- **Replica ids.** Counters and version vectors grow with the number of replicas that ever wrote. In a browser-based app every session can be a new replica.
- **History.** Libraries like Automerge keep the full change history by design, which enables time travel, diffing and branching, but means the document never shrinks.

The good news is that engineering has closed most of this gap. The key observation is that people type in **runs**: consecutive characters from one author usually have consecutive ids and each one's left origin is the previous character. Storing a run as one entry ("alice, ids 18 to 240, each after the previous") instead of 223 entries collapses the metadata enormously. Yjs and Automerge both use run-length encoding of this kind in memory and on disk, and Automerge 2.0 (2023) was rewritten in Rust with a compact columnar binary format. Joseph Gentle's widely read 2021 post "5000x faster CRDTs" showed how far a careful implementation of these tricks could take a text CRDT, and his later work with Kleppmann on **Eg-walker** keeps only a plain text plus an event graph and rebuilds CRDT state on demand when merging concurrent branches, which makes the common no-concurrency case nearly as cheap as a plain string.

Tombstones are harder. You can only **garbage-collect** a tombstone once you know every replica has seen the delete, because a replica that has not could still send an insert that references it. In a closed system of servers that is achievable with a little coordination (track what everyone has acknowledged). In an open system where a laptop might come back after six months, you either never collect, or you declare a cutoff and force stale replicas to re-sync from a snapshot. Most products make that second choice quietly. That is a reminder that "no coordination" usually means "no coordination on the write path", not "no coordination anywhere".

## 7. Case study: Figma took the ideas and kept the server

Figma's multiplayer editing is one of the most-cited real-world designs in this space, and Evan Wallace's 2019 post "How Figma's multiplayer technology works" is worth reading in full. The interesting part is what they chose **not** to do.

Figma considered OT and decided it was more complex than they needed: OT is built around text, and a design file is not text. They also did not ship a pure peer-to-peer CRDT. Instead they built a system **inspired by CRDTs** with a **central server as the authority**. Their reasoning was that they already had a server in the loop for every file, so they could use it to simplify things that decentralised CRDTs must handle with extra metadata.

The data model is a **tree of objects**, each object a map of properties (an object with id, say, holding x, y, fill, parent and so on). Conflict handling then follows from that shape:

- **Per-property last-writer-wins.** Two people changing **different** properties of the same object never conflict. Two people changing the **same** property of the same object conflict, and the server's order decides: the last value the server receives wins. This is essentially an LWW map, but with the server's arrival order instead of timestamps, so there is no clock to trust.
- **Optimistic local edits.** Clients apply their own changes immediately. When the server echoes changes from others, a client **drops incoming changes that conflict with its own unacknowledged edits**, because its own edit will arrive at the server later and win there anyway. This avoids the flicker where your value briefly reverts to someone else's before snapping back.
- **Client-generated ids.** Each client generates object ids that cannot collide with other clients' ids, so objects can be created without asking the server first.
- **Delete and undo.** Deleting an object removes it on the server. Its data is kept in the **undo history of the client that deleted it**, so undoing the delete recreates it, rather than the server retaining tombstones forever.
- **Ordering children.** Sibling order uses **fractional indexing**: each child's position is a fraction between its neighbours, so inserting between two objects never renumbers the others. Concurrent inserts at the same spot can pick the same position, which the server can tie-break.
- **Reparenting and cycles.** Moving objects between parents can create a cycle when two people move things concurrently. The server **rejects** a parent change that would create a cycle, and clients temporarily hide objects caught in a pending cycle until the server responds. This is the tree-move problem from section 5, solved with a referee instead of a clever algorithm.
- **Reconnect.** After a disconnection, the client downloads a fresh copy of the document, reapplies its offline edits on top, and resumes syncing over WebSockets.

The lesson is not that CRDTs are wrong. It is that **if you already have a server in the loop, you can use it to buy simplicity**: a single arrival order replaces logical clocks, the server can reject the rare dangerous operation, and clients can be thin. What you give up is the ability for two clients to collaborate with each other without the server, which Figma never needed. Many later "sync engines" make the same trade.

## 8. Local-first software

In 2019, Martin Kleppmann, Adam Wiggins, Peter van Hardenberg and Mark McGranaghan of the research lab Ink and Switch published "Local-first software: You own your data, in spite of the cloud". It argues that cloud apps gave us collaboration at the cost of ownership: your documents live on someone else's server, stop working offline, and disappear when the company does. They proposed seven ideals for software that keeps the primary copy of the data **on your device**:

1. **Fast.** No spinners: reads and writes hit local storage.
2. **Multi-device.** Your data syncs across your devices.
3. **Offline.** Everything works without a network.
4. **Collaboration.** Real-time and asynchronous collaboration still work.
5. **Longevity.** Your data stays usable for decades, even if the vendor disappears.
6. **Privacy.** Data can be end-to-end encrypted, since servers need not read it.
7. **User control.** You can copy, modify and delete your data without permission.

CRDTs are the enabling technology, because they let every device be a full replica that merges with the others without a central authority. The authors built prototypes on **Automerge**, a JSON CRDT: a Trello-like board (Trellis), a collaborative drawing app, and a media canvas called PushPin. Their findings are worth knowing because they come from building, not theorising:

- **Conflicts were less of a problem than expected.** In real use, people rarely edited the same thing at the same moment, and automatic merges were usually what users wanted. The authors suggested that showing history and letting users see what changed matters more than clever automatic resolution.
- **Performance and metadata were the real problem.** Keeping full history made documents large and slow at the time (this is the problem section 6 describes being solved since).
- **Peer-to-peer networking was immature.** NAT traversal and discovery are hard, so in practice **servers are still useful**, as relays and always-online peers, as long as they are not the only copy.
- **History is hard to truncate**, for the tombstone reasons above.

The movement has grown since. There are now conferences and a broad ecosystem: Automerge and Yjs as libraries, Automerge-repo and y-websocket for networking, and products that adopt some or all of the ideals. Not all of them use CRDTs. Linear, for instance, is often cited for its fast local-first feel, but its sync engine is built around a server that orders changes, closer to Figma than to Automerge. Replicache and its successor Zero run "mutators" optimistically on the client and then re-run them authoritatively on the server, rebasing the client on the result. ElectricSQL and PowerSync sync subsets of a Postgres database to a local SQLite or in-browser store. These give the speed and offline ideals while keeping a server-side source of truth that can enforce invariants.

## 9. Choosing an approach

You rarely need to pick "CRDT or not" for the whole system. Pick per piece of data.

**Use plain server writes with locking or transactions** when the data has invariants that span replicas (balances, inventory, unique usernames, seat bookings), when conflicts must be rejected rather than merged, or when offline editing is not a requirement. CRDTs cannot enforce "at most N" and will happily let two offline replicas both book seat 12A.

**Use a server-authoritative sync engine** (the Figma, Linear, Replicache pattern) when you want instant local edits and good offline behaviour, you are happy for the server to be required to collaborate, and you need the server to validate or reject some operations. You get simple LWW-per-field semantics for most data, a single order to reason about, and a place to enforce permissions and invariants. Most business apps belong here.

**Use a CRDT library** (Yjs, Automerge, or a database with CRDT types) when:

- You need collaborative **text** or rich text, where good merge behaviour is genuinely hard and these libraries have years of work behind them. Many editors that run through a central server still use Yjs for the document itself, because the sequence problem is the same either way.
- You need **peer-to-peer** or long offline periods with arbitrary merge order.
- You run **multi-region active-active** writes and want counters and sets that merge without cross-region coordination (Redis Active-Active and Riak are examples).
- You want **history, branching and diffing** as first-class features.

A few practical rules apply whichever you choose:

- **Design merge semantics with product, not just engineering.** Add-wins or remove-wins, LWW or keep-both, should match what users expect for each field.
- **Keep validation somewhere.** Even with a CRDT, a server peer can refuse to relay changes from a client that lacks permission, and can reject documents that violate schema.
- **Plan schema evolution.** Replicas may run different app versions for months. Treat the document format like a public API (see the API design reading) and add fields rather than repurpose them.
- **Plan for compaction.** Decide up front when you will snapshot and drop history, and what happens to a replica that comes back after that point.
- **Show history.** As the Ink and Switch team found, letting users see who changed what resolves more confusion than any merge rule.

## Key takeaways

- Concurrent edits conflict because operations that refer to positions or overwrite values do not commute. Locks avoid conflict by refusing concurrency, LWW by discarding work, OT by transforming operations through a central order, and CRDTs by designing operations that commute.
- **Strong eventual consistency** means replicas that have seen the same updates are in the same state, in any order, without coordination. It guarantees agreement, not that the result matches anyone's intent, and it cannot enforce cross-replica invariants.
- **State-based** CRDTs merge whole (or delta) states with a commutative, associative, idempotent merge and tolerate any network. **Operation-based** CRDTs ship small operations but need exactly-once causal delivery.
- The building blocks are per-replica counters, LWW and multi-value registers, observed-remove sets with add-wins semantics, and maps composed of these.
- Text CRDTs give every character a permanent unique id and deterministic ordering for concurrent inserts; modern algorithms avoid interleaving and use run-length encoding to keep metadata small.
- Tombstones and history can only be collected when every replica has seen them, so "coordination-free" systems still need some coordination for garbage collection.
- Figma used CRDT-style per-property LWW, client-side ids and fractional indexing, but kept a central server to order writes, reject cycles and simplify everything else. Most business apps should start with that pattern and reach for a full CRDT library for text, peer-to-peer or active-active needs.

## Discussion questions

1. Your team's task tracker lets people edit task titles, descriptions, assignees and a "story points" number offline. For each field, would you choose LWW, a multi-value register, a counter, or a text CRDT? Where would you want the server to have the final say?
2. Figma's clients drop incoming server changes that conflict with their own unacknowledged edits. What could go wrong if a client's edit is later rejected by the server (say, for permissions)? How would you make the client recover?
3. An OR-Set gives add-wins semantics. Think of one feature where add-wins is right and one where remove-wins is clearly safer. How would you explain the difference to a product manager?
4. A user's laptop has been offline for eight months and comes back with edits to a document whose tombstones you garbage-collected two months ago. What are your options, and which would you ship?
5. You are adding multi-region active-active writes to a service that stores user profiles and a "followers" count. Which parts can be CRDTs, and which still need a single home region or a transaction?

## Sources

- Evan Wallace, "How Figma's multiplayer technology works", Figma blog, October 2019. https://www.figma.com/blog/how-figmas-multiplayer-technology-works/
- Martin Kleppmann, Adam Wiggins, Peter van Hardenberg, Mark McGranaghan, "Local-first software: You own your data, in spite of the cloud", Onward! 2019 / Ink and Switch. https://www.inkandswitch.com/local-first/
- Marc Shapiro, Nuno Preguiça, Carlos Baquero, Marek Zawirski, "Conflict-free Replicated Data Types", SSS 2011, and the companion INRIA report "A comprehensive study of Convergent and Commutative Replicated Data Types" (RR-7506, 2011).
- Paulo Sérgio Almeida, Ali Shoker, Carlos Baquero, "Delta State Replicated Data Types", Journal of Parallel and Distributed Computing, 2018.
- C. A. Ellis and S. J. Gibbs, "Concurrency control in groupware systems", SIGMOD 1989; Nichols et al., "High-latency, low-bandwidth windowing in the Jupiter collaboration system", UIST 1995.
- Hyun-Gul Roh et al., "Replicated abstract data types: Building blocks for collaborative applications" (RGA), JPDC 2011.
- Petru Nicolaescu et al., "Near Real-Time Peer-to-Peer Shared Editing on Extensible Data Types" (YATA / Yjs), GROUP 2016.
- Martin Kleppmann et al., "Interleaving anomalies in collaborative text editors", PaPoC 2019; Matthew Weidner and Martin Kleppmann, "The Art of the Fugue: Minimizing Interleaving in Collaborative Text Editing", 2023.
- Martin Kleppmann et al., "A highly-available move operation for replicated trees", IEEE TPDS 2021.
- Geoffrey Litt et al., "Peritext: A CRDT for Collaborative Rich Text Editing", CSCW 2022 / Ink and Switch.
- Joseph Gentle, "5000x faster CRDTs: An Adventure in Optimization", 2021; Joseph Gentle and Martin Kleppmann, "Collaborative Text Editing with Eg-walker: Better, Faster, Smaller", EuroSys 2025.
- Giuseppe DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store", SOSP 2007.
- Automerge and Yjs documentation (automerge.org, docs.yjs.dev); Redis Active-Active and Riak data types documentation.

*Verification note: the Figma design details (server authority, per-property last-writer-wins, dropping conflicting server changes, client-generated ids, undo-history deletes, fractional indexing, cycle rejection, reconnect behaviour) and the local-first ideals and prototype findings were checked against the original posts today, along with the SEC definitions in the 2011 CRDT paper. Descriptions of the other papers, the library internals (Automerge 2.0's Rust rewrite, Yjs run-length encoding, Eg-walker) and the products named in section 8 (Linear, Replicache/Zero, ElectricSQL, PowerSync) are from memory and are summarised at a high level; check the linked documentation before relying on specifics.*
