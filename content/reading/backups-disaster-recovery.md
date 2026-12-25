---
title: "Backups and disaster recovery: RPO, RTO and restores that actually work"
date: 2026-12-25
summary: How to protect data against every way it gets lost, not just dead disks. Covers the failure taxonomy (hardware, operators, bugs, attackers, providers), RPO and RTO, logical versus physical backups, snapshots, incrementals and continuous log archiving for point-in-time recovery (with PostgreSQL's archive rules, timelines and incremental backups), why replication is not a backup, delayed replicas, the 3-2-1 rule and immutable copies with S3 Object Lock, three real incidents (GitLab 2017, Code Spaces 2014, UniSuper and Google Cloud 2024), restore testing and drills, backing up keys, config and SaaS data, DR strategies from backup-and-restore to active-active, and a checklist.
tags: databases, infrastructure, security
daily: true
---

On 31 January 2017, a GitLab engineer trying to rebuild a lagging database replica ran a delete command on the wrong server and wiped about 300 GB of the production PostgreSQL data directory. GitLab had five different backup and replication mechanisms. When they went to restore, none of them worked as intended: the nightly dumps had been silently failing, the failure emails had been rejected, disk snapshots weren't enabled for the database, and the replica had just been wiped as well. They recovered from a snapshot an engineer had happened to take six hours earlier for unrelated testing, and lost six hours of user data. The lesson GitLab drew, and that most teams relearn the hard way, is that **nobody cares about backups; they care about restores**. This reading covers how to design backups around the failures that actually happen, what RPO and RTO mean in practice, how point-in-time recovery works, why copies must be isolated and immutable, and how to prove a restore works before you need it.

## 1. What you are protecting against

"Backups" is a single word for defences against very different failures, and each failure needs a different kind of copy.

- **Hardware failure.** A disk, host or rack dies. Redundancy handles this: RAID, replicas, multi-AZ deployments, object storage with erasure coding. This is the failure most systems are well protected against, and it's the least interesting one.
- **Operator error.** Someone runs `DROP TABLE` in the wrong terminal, deploys a migration that deletes a column, or wipes the wrong data directory. Replicas copy the mistake within milliseconds. You need a copy **from before** the mistake.
- **Software bugs and corruption.** A bug writes wrong values for a week before anyone notices; a storage layer silently corrupts pages. You need copies from far enough back, and a way to find the last good point.
- **Malicious action.** An attacker with stolen credentials deletes data and backups, or ransomware encrypts everything it can reach. You need copies the attacker **can't reach or can't delete**, even with administrator access.
- **Provider or account loss.** Your cloud account is suspended, closed, compromised, or deleted by the provider's own mistake. You need a copy **outside** that account, possibly outside that provider.
- **Site or region disaster.** Fire, flood, a long regional outage. You need copies in another region, and a plan to run there.

A useful exercise is to write these six down for each important datastore and, next to each, name the specific copy that would survive it. Gaps are usually obvious. Many teams discover that everything they have protects against hardware failure and almost nothing protects against the other five.

## 2. RPO and RTO

Two numbers turn "we have backups" into requirements:

- **Recovery Point Objective (RPO):** how much data you can afford to lose, measured as time. An RPO of 24 hours means losing everything since last night is acceptable. An RPO of 5 minutes means it isn't.
- **Recovery Time Objective (RTO):** how long you can afford to be down while recovering. An RTO of 4 hours means service must be back within 4 hours of the incident.

These are business decisions, not technical ones. A payments ledger might need an RPO near zero; an analytics warehouse that can be rebuilt from source might tolerate days. Agreeing the numbers with product owners up front avoids the worst conversation in incident response, which is discovering mid-outage that the business assumed "we never lose data."

Two practical points. First, **RPO is set by how often you capture changes**, and RTO by how fast you can restore and catch up. Nightly dumps give an RPO of up to 24 hours however fast you restore. Continuous log archiving gives an RPO of seconds, but if restoring the base backup takes 18 hours, your RTO is at least 18 hours. Second, **the numbers you have are the ones you've measured in a restore test**, not the ones in the design document. GitLab's recovery took around 18 hours, mostly because the snapshot was on slow, throttled staging disks (about 60 Mbps, per their post-mortem). Nobody had measured that before the incident.

## 3. Kinds of backup

### Logical backups

A **logical** backup exports data as SQL statements or rows: `pg_dump`, `mysqldump`, `mongodump`, a DynamoDB export to S3. Advantages: portable across versions and architectures, easy to restore a single table, human-inspectable. Disadvantages: slow to take and very slow to restore for large databases (every index is rebuilt), and a dump is a single point in time, so RPO equals the interval between dumps. Logical backups are great as a secondary copy and for small databases; they're usually not enough as the primary strategy for large ones.

They also fail in quiet ways. GitLab's dump job ran `pg_dump` 9.2 against a PostgreSQL 9.6 server, which fails, and the job had been producing nothing. The S3 bucket meant to hold the dumps was empty.

### Physical backups and snapshots

A **physical** backup copies the database's files. Done naively while the database is running, the copy is inconsistent, because files change during the copy. Two approaches make it safe:

- **Database-aware base backups** (`pg_basebackup`, Percona XtraBackup, Oracle RMAN) copy the files while recording the log position at start and end, so the copy plus the log written during it can be made consistent at restore time. PostgreSQL's documentation notes that the file copy itself doesn't need to be consistent, because WAL replay fixes it.
- **Storage snapshots** (EBS, persistent disk, LVM, ZFS) capture a volume at an instant. A snapshot of a single volume is **crash-consistent**: equivalent to pulling the power cord, which a database with a write-ahead log can recover from. If the database spans several volumes, you need a multi-volume snapshot taken atomically, or the database's backup mode, to keep them consistent with each other.

Physical backups restore much faster than logical ones (copy files and start), but are tied to the database version and platform, and restore the whole cluster at once.

### Full, incremental and differential

Copying everything every night gets expensive. **Incremental** backups copy only what changed since the previous backup; **differential** backups copy what changed since the last full one. Restoring an incremental chain means applying the full backup and then every increment in order, so long chains make restores slower and more fragile. A common pattern is a weekly full, daily incrementals, and continuous log archiving. PostgreSQL 17 added native incremental base backups (`pg_basebackup --incremental`, combined at restore time with `pg_combinebackup`); its docs warn that PostgreSQL doesn't track the dependencies between backups for you, so losing one link breaks the chain. Tools such as pgBackRest, WAL-G and Barman had offered block-level incrementals for years.

### Continuous archiving and point-in-time recovery

The most powerful technique for databases is to combine a base backup with a **continuous archive of the write-ahead log** (WAL in PostgreSQL, the binary log in MySQL, the oplog in MongoDB). Every committed change is in the log, so restoring a base backup and replaying the log lets you stop at **any moment** you choose: just before the bad `DELETE`, just before the deploy. That's point-in-time recovery (PITR).

<!--diagram:pitr-timeline-1225-->

PostgreSQL's documentation spells out the details that matter:

- Archiving needs `wal_level` of `replica` or higher, `archive_mode = on`, and an `archive_command` or `archive_library`. The command must return zero **if and only if** the file was archived safely, because zero tells PostgreSQL it can recycle the segment. It should refuse to overwrite an existing archive file, and the docs warn that `cp -i` returns zero even when the target exists, so it isn't safe to rely on.
- You need an unbroken WAL sequence from the start of a base backup to the recovery target. Set up and test archiving **before** taking the first base backup.
- Recovery targets can be a timestamp, a named restore point (`pg_create_restore_point` before a risky migration is cheap insurance), a transaction ID or an LSN.
- Each completed recovery starts a new **timeline**, so you can recover, look around, and recover again to a different point without the histories getting confused. Keep the small timeline history files.
- If archiving fails, WAL accumulates locally, and a full `pg_wal` disk makes PostgreSQL shut down. Monitor archive failures and lag.

GitLab didn't have WAL archiving enabled in 2017; their replica fell behind because the primary had already recycled WAL segments it needed, which is what started the chain of events. Their corrective actions included continuous WAL archiving and evaluating PITR tools.

**Managed databases** give you much of this out of the box: Amazon RDS and Aurora, Cloud SQL and Azure Database keep automated backups with PITR within a retention window, and DynamoDB offers point-in-time recovery over a rolling window of up to 35 days. These are excellent, but they live inside the same account and provider as the database, which matters for section 5.

## 4. Replication is not a backup

A replica is a continuously updated copy. That's exactly what you want when a host dies, and exactly what you don't want when someone deletes data: the delete is replicated in milliseconds. Multi-AZ, read replicas, RAID and erasure-coded object storage are **availability** features. GitLab's post-mortem says it plainly: replication was meant for failover, not recovery, and the secondary had been wiped too.

There is a useful middle ground: a **delayed replica**. PostgreSQL's `recovery_min_apply_delay` (and MySQL's `SOURCE_DELAY`) keeps a replica deliberately an hour or a few hours behind. If someone drops a table, you pause the delayed replica, replay up to just before the mistake, and copy the data back, often much faster than restoring a full backup. It's not a substitute for backups (it shares the same account and credentials, and only covers the delay window), but it can cut RTO dramatically for the most common operator errors.

Object storage has an equivalent: **versioning**. With S3 versioning on, an overwrite or delete creates a new version or a delete marker instead of destroying the old data. Combined with lifecycle rules that expire old versions after some days, it's a cheap undo window for buckets.

## 5. Isolation and immutability

A backup that the same credentials can delete is not a backup against attackers, ransomware or a bad automation script. Two incidents make the point.

**Code Spaces (June 2014).** A code-hosting company's AWS control panel was compromised, and the attacker demanded money. When the company tried to regain control, the attacker deleted EBS snapshots, S3 buckets, machine images and instances. The backups and replicas were managed from the same account, so they went too. The company effectively ceased to exist within days.

**UniSuper and Google Cloud (May 2024).** Google's own post-incident report describes how, in early 2023, its operators provisioned one of the Australian pension fund's Google Cloud VMware Engine private clouds using an internal tool and left one parameter blank. The system applied an unknown default fixed term of one year, and when the term ended, the private cloud was **automatically deleted**, with no customer notification. Recovery took days of round-the-clock work. What made it possible: the customer's backups in Google Cloud Storage weren't affected, and it also had **third-party backup software** and copies. Google credited the customer's resilient architecture; UniSuper's members still went about two weeks without full online access.

The classic rule of thumb is **3-2-1**: three copies of the data, on two different kinds of media, one off-site. Modern variants add "1" more (one copy immutable or air-gapped) and "0" (zero errors when verifying restores). In cloud terms:

- **Separate account, separate credentials.** Copy backups into a dedicated backup account (or project/subscription) whose credentials production systems and most engineers don't have. Production can write new backups; it can't delete old ones.
- **Immutable storage.** S3 Object Lock stores objects write-once-read-many. In **governance** mode, only principals with a special bypass permission can delete or shorten retention. In **compliance** mode, nobody can, "including the root user in your AWS account," until the retention period ends; AWS's docs note the only way to remove such objects early is to close the account. Legal holds lock objects indefinitely until removed. Object Lock requires versioning. Other providers offer equivalents (Azure immutable blob storage, GCS bucket lock), and AWS Backup has a vault lock feature for its own backups.
- **Another region, and sometimes another provider.** Region-level disasters are rare but real. Provider-level account loss is rarer, but UniSuper shows it isn't zero. For the data whose loss would end the business, a copy outside the primary provider is reasonable insurance.
- **Retention long enough to cover detection time.** Ransomware and slow corruption are often discovered weeks later. If you keep seven days of backups and the problem started ten days ago, every backup contains it.

## 6. The GitLab incident in full

It's worth walking through GitLab's post-mortem, because nearly every failure in it is common and preventable.

- **The trigger.** Around 19:00 UTC, database load spiked, suspected to be spam, along with a background job deleting a flagged user's data. The replica fell behind and, because the primary had recycled the WAL it needed and archiving wasn't enabled, the replica had to be rebuilt from scratch.
- **The rebuild.** `pg_basebackup` appeared to hang. Engineers tried configuration changes; raising `max_wal_senders` stopped PostgreSQL from restarting until `max_connections` was lowered from 8,000 to 2,000. Around 23:30, intending to clear the replica's data directory to retry, an engineer ran the delete on the primary. They stopped it within seconds, but about 300 GB was gone.
- **The backups.**
  - The `pg_dump` job used the wrong client version and had been failing; the S3 bucket was empty.
  - Failure notifications were sent by cron email, and the receiving server rejected them because they weren't DMARC-signed. Nobody knew.
  - Azure disk snapshots weren't enabled for the database servers.
  - LVM snapshots existed, but were taken daily for copying data to staging, not designed as backups. One happened to be about six hours old because an engineer had taken it manually that afternoon.
  - The replica, as above, was gone.
- **The restore.** They restored from the six-hour-old staging snapshot. Copying it to production over slow, throttled disks took about 18 hours. They bumped database sequences by 100,000 so new IDs wouldn't collide with any that users had seen during the lost window, and restored webhooks separately. Data from roughly 17:20 to 23:30 UTC was lost: GitLab estimated at least 5,000 projects, 5,000 comments and about 700 new user accounts. Git repositories and wikis weren't affected.
- **The response.** GitLab livestreamed the recovery and published the post-mortem openly, which is why the industry learned so much from it. Corrective actions included hourly snapshots, automated restore testing, continuous WAL archiving, a backup monitoring dashboard and **assigning an owner for data durability**.

Notice the pattern: every mechanism existed on paper, and each one failed for a different mundane reason (version mismatch, email filtering, a setting not enabled, a snapshot designed for another purpose). None would have been caught without trying to restore.

## 7. Restore is the product

If you take one practice from this reading, take this: **test restores automatically and regularly**, and alert when they fail.

- **Automated restore verification.** On a schedule (daily for critical databases), restore the latest backup into a scratch environment, start the database, and run checks: row counts on key tables compared with production, the newest record's timestamp (proves RPO), a few application-level queries, `pg_amcheck` or equivalent integrity checks. Record how long the restore took (proves RTO). Tear it down.
- **Alert on absence, not just failure.** A backup job that never runs produces no failure. Monitor "time since last successful backup" and "time since last successful restore test" and page when they exceed a threshold. Don't rely on email from cron; GitLab's lesson is that the alert path itself must be tested.
- **Game days.** A few times a year, run a realistic drill: "a migration dropped the `orders` table at 14:02; restore it." Use the runbook, time each step, and fix what's slow or unclear. Rotate who leads it so knowledge isn't held by one person.
- **Partial restores.** The most common real request isn't "restore the whole database" but "restore this one customer's data from yesterday" or "recover the rows that bad job deleted." Practise restoring to a side instance and copying specific rows back, and think about referential integrity and IDs when you do. Tools that support table-level or tenant-level restore save hours.
- **Know your bottlenecks.** Restore time is usually dominated by copying bytes (network and disk throughput) and replaying logs. Measure both. Faster storage for restore targets, parallel restore tools, and more frequent base backups (shorter log replay) all reduce RTO.

## 8. Back up more than the database

Data loss incidents often involve things nobody thought of as data.

- **Encryption keys.** If backups are encrypted with a KMS key and that key is deleted or the account is lost, the backups are unreadable. Keep key material recoverable in the backup account, understand your KMS's deletion waiting period, and make sure restores don't depend on the production account existing.
- **Infrastructure and configuration.** Infrastructure as code in version control lets you recreate the environment; without it, a restore produces a database with nowhere to run. UniSuper's recovery included restoring network and security configuration, not just data.
- **Secrets and certificates.** Recovering into a new account or region needs credentials, DNS control and certificates.
- **Object storage and files.** User uploads in buckets need versioning, replication and isolated copies like databases do.
- **Kubernetes state.** etcd snapshots, or better, declarative manifests in Git plus backups of persistent volumes (tools such as Velero).
- **SaaS data.** Source code hosting, issue trackers, documents and CRM data live in someone else's system under a shared responsibility model. Most SaaS providers protect against their own hardware failure, not against your admin deleting a workspace.

## 9. Retention, privacy and cost

Backups keep data you may be obliged to delete. A user who exercises a right to erasure under GDPR has their data in last month's backups too. Common approaches: keep retention as short as recovery needs allow, document that backups expire on a schedule, and for strong guarantees use **crypto-shredding** (encrypt each user's or tenant's data with its own key and destroy the key to make all copies unreadable). Backups also need the same access controls and encryption as production, because a stolen backup is a data breach.

Cost scales with copies × size × retention. Tiered storage (recent backups on fast storage, older ones on archive classes), incremental backups and compression keep it reasonable. But compare the cost with the price of losing the data, and spend on the copies that cover gaps in section 1, not on a fifth copy that protects against hardware failure again.

## 10. Disaster recovery strategies

Backups are one end of a spectrum of disaster recovery strategies, usually described in four tiers (AWS's DR whitepaper uses these names):

| Strategy | What runs in the recovery region | Typical RPO | Typical RTO | Cost |
|---|---|---|---|---|
| Backup and restore | Nothing; backups are copied there | Hours | Hours to a day | Lowest |
| Pilot light | Core data replicated; minimal infrastructure ready to scale | Minutes | Tens of minutes to hours | Low |
| Warm standby | A scaled-down but working copy of the system | Seconds to minutes | Minutes | Medium |
| Multi-site active-active | Full capacity serving traffic in several regions | Near zero | Near zero | Highest |

Replication-based strategies improve RTO and RPO for site loss but don't replace backups, for the same reason replicas don't: a bad write or an attacker's deletion is replicated to every region. Every tier still needs point-in-time backups and an isolated copy. And the failover itself needs practice; a standby region that has never taken traffic has probably drifted from production.

## 11. A checklist

1. For each important datastore, list the six failure types and the copy that survives each.
2. Agree RPO and RTO with the business, per system.
3. Use continuous log archiving with PITR for databases where RPO is under a day; take base backups often enough to keep log replay short.
4. Keep at least one copy in a separate account with separate credentials, and make it immutable (Object Lock or equivalent) with retention longer than your worst-case detection time.
5. Keep a copy in another region; for existential data, consider another provider.
6. Add delayed replicas or versioning for fast recovery from common operator mistakes.
7. Restore automatically and regularly, check the data, and record restore time; alert on stale backups and stale restore tests through a monitored channel.
8. Run game days with realistic scenarios, including partial restores.
9. Back up keys, configuration, secrets, object storage and SaaS data, and make sure restores don't depend on the production account.
10. Give data durability a named owner.

## Key takeaways

- Backups defend against six different failures: hardware, operators, bugs, attackers, providers and site disasters. Redundancy covers only the first.
- RPO (data you can lose) is set by how often you capture changes; RTO (time to recover) by how fast you can restore. Only measured restores tell you either.
- Physical base backups plus continuous WAL or binlog archiving give point-in-time recovery to any moment. PostgreSQL's archive command must return zero only on success and must not overwrite files; test archiving before the first base backup.
- Replication and multi-AZ copy mistakes instantly. Delayed replicas and versioning give a cheap undo window, not a backup.
- Isolate and lock at least one copy: separate account, separate credentials, immutable storage (S3 Object Lock compliance mode can't be overridden even by root), long retention.
- GitLab (2017) had five mechanisms and none worked; Code Spaces (2014) lost backups with its account; UniSuper (2024) survived a provider-side deletion because it had backups the deletion didn't reach.
- Test restores automatically, alert on missing backups and restore tests, practise partial restores, and back up keys and configuration too.

## Discussion questions

1. Take your most important database. For each of the six failure types, which specific copy would you restore from, how old would it be, and who has credentials that could delete it?
2. When did someone last restore a production backup end to end, and how long did it take? If the answer is "never" or "I don't know," what would an automated weekly restore test need?
3. Your team runs a migration that silently corrupts one column, and it's noticed nine days later. What is the newest backup you could use, and how would you recover the good data without losing nine days of other writes?
4. Which parts of your system (keys, DNS, CI secrets, SaaS tools, infrastructure definitions) would you need to restore service in a brand-new cloud account? Where are they backed up?
5. Is your current disaster recovery tier (backup and restore, pilot light, warm standby, active-active) the one your RTO and RPO require? What would it cost to move one tier up, and what would it cost not to?

## Sources

- GitLab, "Postmortem of database outage of January 31", February 2017. https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
- Google Cloud blog, post-incident details on the Google Cloud VMware Engine incident affecting UniSuper, May 2024. https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident
- InfoWorld, "Murder in the Amazon cloud" (Code Spaces), June 2014. https://www.infoworld.com/article/2608076/murder-in-the-amazon-cloud.html
- PostgreSQL documentation, "Continuous Archiving and Point-in-Time Recovery (PITR)", version 18. https://www.postgresql.org/docs/18/continuous-archiving.html
- Amazon S3 User Guide, "Locking objects with Object Lock". https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- AWS, "Disaster Recovery of Workloads on AWS: Recovery in the Cloud" whitepaper (DR strategy tiers).
- pgBackRest, WAL-G and Barman documentation; Percona XtraBackup documentation; Velero documentation.
- Google, *Site Reliability Engineering* (O'Reilly, 2016), chapter 26, "Data Integrity: What You Read Is What You Wrote".
- Earlier readings on this site: WAL and crash recovery, replication and failover, Postgres MVCC, secrets management, Magic Pocket case study, cell-based architecture.

*Verification note: the GitLab timeline, backup failures, data-loss estimates, recovery steps and corrective actions; the UniSuper incident details from Google's report; the Code Spaces account takeover and deletions; PostgreSQL's archiving rules, recovery targets, timelines and incremental-backup caveat; and S3 Object Lock's governance and compliance semantics were checked against the cited pages today. The PostgreSQL 17 version for incremental backups, managed-database PITR windows, MySQL delayed replication, the DR strategy tiers and typical RPO/RTO ranges, UniSuper's roughly two-week member impact (from press coverage), and the 3-2-1-1-0 variant are from memory and the cited docs rather than re-checked today. The failure taxonomy and checklist are my synthesis.*
