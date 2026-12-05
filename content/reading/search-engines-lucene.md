---
title: "How search engines work: inverted indexes, BM25 and Lucene under Elasticsearch"
date: 2026-12-05
summary: What happens between typing a query into a search box and getting ranked results. Covers why databases struggle with text search, the inverted index and postings lists, text analysis (tokenizing, normalizing, stemming, synonyms), relevance scoring from TF-IDF to BM25 and its k1 and b parameters, query execution and top-k with WAND/block-max skipping, Lucene's immutable segments, near-real-time refresh, merges and deletes, how Elasticsearch and OpenSearch distribute indexes into shards and replicas, shard sizing, keeping search in sync with a primary database, Postgres full-text search, and when to use each.
tags: databases, distributed systems
daily: true
---

Search looks easy until you try to build it. A user types "running shoes" and expects documents containing "Running Shoe", "shoes for runners" and maybe "trainers", ranked so that the most relevant come first, out of millions of products, in under 100 milliseconds. A relational database with `WHERE title LIKE '%running%'` can't do this well: the leading wildcard prevents any B-tree index from being used, so it scans every row; it matches "running" but not "run" or "Running"; and it has no notion of which match is *better*. Search engines solve these problems with a different data structure, the **inverted index**, a text-processing pipeline called **analysis**, and a statistical **relevance model**, most commonly BM25. Nearly every mainstream search engine (Elasticsearch, OpenSearch, Solr) is built on the same Java library, **Apache Lucene**, whose design choices (immutable segments, periodic refresh, background merges) explain much of how these systems behave in production. This piece walks through each layer, then covers distribution, keeping search in sync with your database, and when Postgres's built-in full-text search is enough.

## 1. The inverted index

A normal ("forward") index maps a document to its contents. An **inverted index** maps each **term** to the list of documents that contain it, the same idea as the index at the back of a book.

It has two parts:

- A **term dictionary**: every distinct term in a field, sorted, so it can be searched quickly. Lucene stores it in a compact structure based on a **finite state transducer (FST)**, which shares prefixes and suffixes between terms and usually fits in memory.
- **Postings lists**: for each term, the sorted list of document IDs containing it, often with extra data: **term frequency** (how often the term appears in that document), **positions** (where it appears, needed for phrase queries like `"running shoes"`), and sometimes character offsets for highlighting.

Because postings lists are sorted integers, they compress well. Lucene stores differences between consecutive IDs (delta encoding) packed into blocks with a small number of bits per value, similar in spirit to the time-series compression covered in the previous reading on TSDBs.

Answering a query becomes list operations:

- `run AND shoe` → **intersect** the two postings lists.
- `run OR jog` → **union** them.
- `shoe NOT trail` → subtract one from the other.
- `"running shoes"` → intersect, then check that the positions are adjacent.

The cost of a query depends on the lengths of the postings lists for its terms, not on the size of the whole collection. That's the core reason search engines are fast.

<!--diagram:inverted-index-1205-->

## 2. Analysis: turning text into terms

Before text goes into the index, an **analyzer** converts it into terms. The same analysis (or a compatible one) must be applied to queries, otherwise the query's terms won't match the indexed ones. An analyzer has three stages:

1. **Character filters** clean the raw text: stripping HTML tags, mapping characters (`&` → `and`), normalizing Unicode.
2. A **tokenizer** splits text into tokens. The standard tokenizer follows Unicode word-boundary rules; others split on whitespace, on punctuation, or into character **n-grams**. Languages written without spaces between words, such as Chinese, Japanese and Thai, need dictionary- or model-based tokenizers.
3. **Token filters** transform the tokens:
   - **lowercasing** and **ASCII folding** (`café` → `cafe`);
   - **stopword** removal (`the`, `a`, `of`), now often skipped because BM25 already gives common words little weight, and stopwords matter in phrases like "to be or not to be";
   - **stemming** (`running`, `runs` → `run`) with algorithmic stemmers like Porter or Snowball, or **lemmatization** with dictionaries, which handles irregular forms (`ran` → `run`);
   - **synonyms** (`sneakers` ↔ `trainers` ↔ `running shoes`), either at index time or query time;
   - **n-gram** or **edge n-gram** filters for partial matching and autocomplete (`sho`, `shoe`, `shoes`).

Analysis decisions are among the most important in a search system, and they're trade-offs. Aggressive stemming improves recall (`university` and `universe` may both become `univers` with some stemmers) at the cost of precision. N-grams make partial matches work but greatly increase index size. Index-time synonyms are fast to query but require reindexing to change; query-time synonyms are flexible but slower and interact awkwardly with phrase queries.

Because different needs conflict, it's common to index the same field several ways: a `title` field analyzed with stemming for full-text matching, a `title.exact` sub-field with minimal analysis for exact matches and boosting, and a `title.autocomplete` field with edge n-grams. In Elasticsearch these are **multi-fields**. Fields that shouldn't be analyzed at all (IDs, tags, status codes) use the **keyword** type and are matched exactly.

## 3. Relevance: from TF-IDF to BM25

Finding matching documents is only half the job; ranking them is what users notice. Classic information retrieval uses three intuitions:

- **Term frequency (TF):** a document that mentions "shoe" five times is probably more about shoes than one that mentions it once.
- **Inverse document frequency (IDF):** a term that appears in few documents ("trail") is more informative than one that appears in almost all of them ("shoe" in a shoe store). IDF is roughly `log(N / df)`, where N is the number of documents and df the number containing the term.
- **Length normalization:** a match in a five-word title means more than a match in a 5,000-word article.

**TF-IDF** combines the first two by multiplying them, and Lucene's original scoring was a TF-IDF model. Its weakness is that term frequency grows without limit: a document that repeats "shoe" 100 times scores far higher than one that mentions it 5 times, which rewards keyword stuffing.

**BM25** (from the Okapi information retrieval system developed by Stephen Robertson, Karen Spärck Jones and colleagues in the 1990s) fixes this. For each query term, it computes roughly:

```text
score = IDF × (tf × (k1 + 1)) / (tf + k1 × (1 − b + b × docLength / avgDocLength))
```

Two parameters control it:

- **k1** controls **term frequency saturation**. Each additional occurrence of a term adds less than the previous one, and the score approaches a ceiling. Lower k1 saturates faster.
- **b** controls **length normalization**, from 0 (ignore document length) to 1 (fully normalize by length).

BM25 is the default similarity in Elasticsearch, OpenSearch and Solr (it replaced TF-IDF as Lucene's default around Lucene 6, Elasticsearch 5.0), with defaults **k1 = 1.2** and **b = 0.75**. Elastic's own guidance is that these defaults work well for most collections and that you should usually try other things first: field boosts, phrase matching, synonyms, fuzziness, better analysis. If you do tune them, evaluate changes against a set of real queries with judged results (Elasticsearch has a Rank Evaluation API for this), and change one thing at a time. Their guidance suggests, for example, a larger k1 for long, varied documents like books, and a lower b for long but focused documents like patents or specifications.

### Beyond BM25

Real search systems rarely rank on text relevance alone:

- **Field boosts:** a match in the title counts more than one in the body.
- **Business signals:** popularity, recency, ratings, stock availability, margin, combined with text scores via function scoring.
- **Learning to rank (LTR):** a model trained on clicks or human judgments re-ranks the top few hundred results using many features, including BM25 scores. Lucene-based engines support this through plugins and rescoring.
- **Semantic and hybrid search:** dense vector embeddings capture meaning ("cheap" ≈ "affordable") that keyword matching misses, while BM25 handles exact terms, names and codes that embeddings blur. Combining the two, for example with reciprocal rank fusion, often beats either alone. The vector search reading covers the ANN indexes involved.

## 4. Running a query fast: top-k and skipping

Most searches only need the top 10 or 20 results, but a query like `shoe OR running OR sale` might match millions of documents. Scoring all of them would be slow.

Modern engines avoid this with **dynamic pruning**. The key idea, from the **WAND** ("weak AND") algorithm and its refinement **block-max WAND**, is to store, for each block of a postings list, the maximum score any document in that block could get. While collecting the top k, the engine tracks the current k-th best score. If the best possible score from the remaining terms for a range of documents can't beat it, the engine skips that range entirely without decoding or scoring it. Lucene added block-max WAND in version 8 (2019), and Elasticsearch exposed it by making exact total hit counts optional: by default, it counts hits accurately only up to 10,000 (`track_total_hits`), which lets it skip work beyond that. This is why search results often say "10,000+ results" rather than an exact number.

Other features rely on different structures:

- **Filters** (`status = active`, `price < 100`) don't affect scoring and can be cached as bitsets, so they're cheap to reuse across queries.
- **Numeric and geo ranges** use a **BKD tree** (a block k-d tree), not the inverted index.
- **Sorting and aggregations** (facets like "count by brand") need the opposite of an inverted index: for each document, the value of a field. Lucene stores this column-oriented as **doc values**, which is what makes Elasticsearch usable as an analytics engine.
- **Fuzzy queries** (`shose` → `shoes`) walk the term dictionary with a **Levenshtein automaton** to find terms within an edit distance, without comparing against every term.

## 5. Inside Lucene: immutable segments

Lucene's storage design explains much of the operational behavior of Elasticsearch and OpenSearch.

A Lucene index is a set of **segments**. Each segment is a complete, self-contained mini-index (term dictionary, postings, doc values, stored fields) over a subset of the documents, and **segments are immutable** once written. Immutability has big advantages: no locking for readers, segments can be cached aggressively by the operating system, and compression can be applied once. The obvious question is how you add, update and delete documents.

- **Adding:** new documents are buffered in memory. Periodically the buffer is written out as a **new segment**.
- **Deleting:** a segment can't be changed, so deletions are recorded in a separate per-segment **live documents bitset**. Deleted documents stay in the segment, still taking space, and are filtered out at query time.
- **Updating:** an update is a delete of the old version plus an add of the new one. There's no in-place update in Lucene, even for one field, which is why frequent updates to large documents are expensive.
- **Merging:** in the background, Lucene **merges** smaller segments into larger ones, physically dropping deleted documents. Merge policies (such as the tiered merge policy) decide which segments to combine, balancing write cost against the number of segments a search has to visit.

If this sounds like an LSM tree (covered in an earlier reading), it is the same idea: buffer writes in memory, flush immutable sorted files, merge them in the background.

### Near-real-time search

Writing a segment and making it durable with `fsync` is expensive. Lucene separates the two:

- A **refresh** writes the in-memory buffer to a new segment in the operating system's file cache and opens it for searching, **without** an `fsync`. This is cheap, and it's what makes new documents visible.
- A **commit** (Elasticsearch calls it a **flush**) `fsync`s segments to disk and writes a commit point. This is expensive and happens less often.

By default, Elasticsearch refreshes every **1 second**, so documents become searchable within about a second of being indexed: search is **near real-time**, not real-time. To avoid wasting work, it only refreshes indices that have received a search request in the last **30 seconds** ("search idle"). You can force visibility for a specific write with `?refresh=wait_for`, or slow refreshes down (`refresh_interval: 30s` or `-1`) during bulk loads to make indexing much faster.

What about durability between commits? Elasticsearch writes every operation to a **translog** (a write-ahead log) before acknowledging it, and by default fsyncs it on each request, so acknowledged writes survive a crash even if they haven't been committed into segments yet. On restart, the translog is replayed.

The practical consequences:

- **Read-your-writes isn't automatic.** An application that indexes a document and immediately searches for it may not find it. Fetching by ID (`GET /index/_doc/id`) is real-time, because it can read the translog, but searching isn't.
- **Update-heavy workloads** create many deleted documents and lots of merge work.
- **Many tiny segments** (from very frequent refreshes) slow searches; merges eventually fix it, at a cost.

## 6. Distributing search: Elasticsearch and OpenSearch

Elasticsearch (and OpenSearch, its 2021 fork) wraps Lucene in a distributed system.

- An **index** is split into **primary shards**. Each shard is a full Lucene index. Documents are routed to shards by hashing their ID (or a custom routing key) modulo the number of primary shards.
- Each primary has zero or more **replica shards** on other nodes, which provide redundancy and extra search capacity.
- A **search** is **scatter-gather**: the coordinating node sends the query to one copy of every shard, each shard returns its top hits (IDs and scores), the coordinator merges them, then fetches the actual documents for the final top results (the "query then fetch" phases).

Some consequences of this design:

- **The number of primary shards is fixed** at index creation, because routing depends on it. Changing it means using the split or shrink APIs (with constraints) or reindexing. Teams that expect growth usually use **time-based indices** or **rollover** (a new index every day or every 50 GB) behind an alias, rather than one ever-growing index.
- **Scores are computed per shard.** IDF depends on document frequencies, which differ slightly between shards. With small or unevenly distributed shards, the same document can get slightly different scores depending on its shard, which surprises people testing with tiny datasets.
- **Deep pagination is expensive.** Asking for results 10,000 to 10,010 means every shard must return its top 10,010, and the coordinator must sort them all. Elasticsearch limits `from + size` to 10,000 by default; for deep paging, use `search_after` with a sort key, which is cursor pagination (see the API design reading).
- **Every shard adds overhead** in memory and cluster state. Elastic's sizing guidance suggests aiming for shards of roughly **10 to 50 GB** and fewer than **200 million documents**, and it caps non-frozen shards at 1,000 per node by default. Thousands of tiny shards, often from daily indices with too many primaries, are a classic cause of slow, unstable clusters.
- **Replication is primary-backup:** writes go to the primary shard, which forwards them to replicas. Elasticsearch has had several historical issues with data loss during network partitions, documented in Kyle Kingsbury's Jepsen analyses; its replication model was substantially hardened in later versions with sequence numbers and primary terms, but it's still wise not to treat a search cluster as the only copy of important data.

## 7. Keeping search in sync with your database

In most architectures, the search index is a **derived copy** of data whose source of truth is a relational or document database. Keeping it in sync is often the hardest part of running search in practice.

Options, roughly from simplest to most robust:

- **Dual writes:** the application writes to the database and then to the search index. Simple, but a failure between the two leaves them inconsistent, and concurrent updates can be applied in the wrong order.
- **Transactional outbox:** the application writes the change and an "index this" event in the same database transaction, and a worker processes the outbox into the index. This guarantees no lost updates (covered in the exactly-once reading).
- **Change data capture (CDC):** a tool like Debezium reads the database's log (the Postgres WAL or MySQL binlog) and publishes changes to Kafka, and a consumer updates the index. This captures every change, including ones made outside the application.
- **Periodic full reindex:** rebuild the index from scratch into a new index, then switch an **alias** to it atomically. Even with CDC, you'll need this for mapping changes, analyzer changes and recovery, so build it early.

Two techniques make syncing safer. **External versioning** (`version_type=external`, using the database's row version or a timestamp) makes Elasticsearch reject an update older than the one it already has, so out-of-order events don't overwrite newer data. **Aliases** let you reindex in the background and switch atomically, with no downtime.

## 8. Postgres full-text search, and when it's enough

Not every application needs a separate search cluster. Postgres has built-in full-text search:

- `to_tsvector('english', title || ' ' || body)` analyzes text into a `tsvector` of normalized lexemes with positions, using configurable dictionaries and stemmers.
- `to_tsquery` or `websearch_to_tsquery` parses queries, including phrases, AND, OR and negation.
- A **GIN index** (generalized inverted index) on the `tsvector` gives the same postings-list structure described above.
- `ts_rank` and `ts_rank_cd` score results, though they're simpler than BM25, and ranking requires reading the matching rows, which gets slow when a query matches many documents.
- The `pg_trgm` extension adds trigram indexes for fuzzy matching, similarity searches and `LIKE '%...%'` queries.

Postgres full-text search is a good fit when the data is already in Postgres, the corpus is moderate (up to millions of documents), and you value transactional consistency (no sync problem: the index is updated in the same transaction) over advanced relevance features. A dedicated engine is worth its operational cost when you need BM25-quality ranking at scale, complex analysis for many languages, faceting over large result sets, high query volume, or hybrid keyword and vector search. Extensions such as ParadeDB's `pg_search`, which embeds a Rust search library (Tantivy) with BM25 into Postgres, are narrowing the gap.

Other options worth knowing: **Apache Solr**, the other long-standing Lucene-based server; **Tantivy**, a Lucene-inspired library in Rust; and lighter engines such as **Meilisearch** and **Typesense**, which prioritize typo tolerance and instant search for applications over large-scale analytics.

## 9. Making search good in practice

Most search quality problems aren't solved by changing the engine. A short checklist:

1. **Collect real queries.** Log what users search for, what they click and what returns zero results. Zero-result queries are the cheapest wins.
2. **Build a judgment set** of a few hundred representative queries with known good results, and measure changes against it (precision at k, NDCG), rather than tuning based on a handful of examples.
3. **Get analysis right first:** language-appropriate stemming, synonyms from your domain, and exact-match sub-fields for boosting.
4. **Boost structure:** title over body, exact over stemmed, phrase over scattered terms.
5. **Blend in business signals** carefully and measure their effect.
6. **Add semantic or hybrid retrieval** where vocabulary mismatch is the main problem.
7. **Watch performance:** shard counts and sizes, refresh interval, slow-query logs, deep pagination and expensive wildcard or regex queries.

## Key takeaways

- An **inverted index** maps terms to **postings lists** of document IDs, with frequencies and positions. Query cost depends on the postings lists touched, not on collection size.
- **Analysis** (character filters, tokenizer, token filters: lowercasing, stemming, synonyms, n-grams) must be compatible at index and query time. Index fields several ways with **multi-fields**; use **keyword** fields for exact values.
- **BM25** improves on TF-IDF with **term-frequency saturation (k1, default 1.2)** and **length normalization (b, default 0.75)**. Tune analysis and boosts before tuning k1 and b, and measure with judged queries.
- Top-k queries use **block-max WAND** to skip documents that can't make the top results; that's why hit counts stop at **10,000** by default.
- **Lucene segments are immutable**: deletes are bitsets, updates are delete-plus-add, and **merges** reclaim space, like an LSM tree.
- **Refresh** (default **1 s**, only on indices searched in the last **30 s**) makes documents visible; **flush** makes them durable; the **translog** protects acknowledged writes in between. Search is **near real-time**.
- Elasticsearch/OpenSearch split indices into **primary shards** (fixed count; use rollover and aliases) and **replicas**; searches **scatter and gather**. Aim for **10-50 GB** shards, use **search_after** for deep paging.
- Keep search in sync with **outbox or CDC**, use **external versioning** and **alias-swapped reindexes**.
- **Postgres** full-text search with **GIN** and `pg_trgm` is enough for many applications and avoids the sync problem.

## Discussion questions

1. Find the most common zero-result queries in your product's search (or imagine what they'd be). Which are analysis problems, which are synonym problems, and which are genuinely missing content?
2. Your users complain that a product they just edited doesn't show up in search for a second or two. Explain why, and list your options.
3. How would you keep a search index consistent with a Postgres database that's also updated by batch jobs and admin scripts?
4. When would you choose Postgres full-text search over Elasticsearch or OpenSearch for a new feature? What would make you switch later?
5. Your cluster has 8,000 shards across 6 nodes, mostly from daily indices with 5 primaries each. What problems would you expect, and how would you fix them?
6. Where would hybrid (keyword plus vector) search help your users, and how would you measure whether it's better?

## Sources

- Elastic documentation: ["Near real-time search"](https://www.elastic.co/docs/manage-data/data-store/near-real-time-search), ["Similarity settings"](https://www.elastic.co/guide/en/elasticsearch/reference/master/index-modules-similarity.html), ["Size your shards"](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards)
- Elastic blog, ["Practical BM25 – Part 3: Considerations for picking b and k1 in Elasticsearch"](https://www.elastic.co/blog/practical-bm25-part-3-considerations-for-picking-b-and-k1-in-elasticsearch), 2018
- S. Robertson and H. Zaragoza, "The Probabilistic Relevance Framework: BM25 and Beyond", Foundations and Trends in Information Retrieval, 2009
- C. D. Manning, P. Raghavan, H. Schütze, *Introduction to Information Retrieval* (Cambridge University Press, 2008), chapters on inverted indexes, compression and scoring
- S. Ding and T. Suel, "Faster Top-k Document Retrieval Using Block-Max Indexes", SIGIR 2011; Elastic blog on "Magic WAND: Faster Retrieval of Top Hits in Elasticsearch" (2019)
- Apache Lucene documentation (segments, merge policies, codecs, FSTs, BKD trees, doc values)
- Elasticsearch: The Definitive Guide, "Inside a Shard" chapters (segments, refresh, flush, translog)
- Kyle Kingsbury, Jepsen analyses of Elasticsearch (2014, 2015)
- PostgreSQL documentation: "Full Text Search", GIN indexes, `pg_trgm`
- Debezium documentation (change data capture)

*Note on verification: the 1-second refresh and 30-second search-idle behavior, BM25 as default with k1 = 1.2 and b = 0.75, Elastic's BM25 tuning advice, and the shard sizing guidance (10-50 GB, under 200 million documents, 1,000 shards per node limit, split/reindex to change primaries) were read from the linked Elastic pages today. The Lucene 6 / Elasticsearch 5.0 switch to BM25, block-max WAND in Lucene 8 and the 10,000 hit-count default, translog behavior, the `from + size` limit, FST/BKD/doc values internals, Jepsen findings, Postgres features and ParadeDB come from documentation and literature as I know them and weren't re-fetched.*
