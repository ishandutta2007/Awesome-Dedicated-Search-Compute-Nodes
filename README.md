# Awesome-Dedicated-Search-Compute-Nodes

## Top Dedicated Search Compute Nodes Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Dedicated Full-Text Search Nodes, Hybrid Lexical + Vector Retrieval, Workload Isolation, Inverted Indexes & High-Throughput Search Engines*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dedicated Search Compute Nodes**. These systems offload resource-intensive full-text indexing, BM25 lexical scoring, fuzzy matching, geospatial queries, and HNSW vector similarity search onto isolated compute nodes—preventing CPU, RAM, and disk I/O contention on primary transactional (OLTP) databases while delivering sub-50ms search latency at scale.



**Examples** include MongoDB Atlas Search Node, Elastic Cloud, Algolia, Typesense Cloud, Meilisearch Cloud, OpenSearch Service, Vespa Cloud, Pinecone, Qdrant, and Weaviate (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed search clusters, instant typo-tolerant search engines, hybrid vector-lexical databases, and embedded search libraries — ideal for search architects, backend engineers, AI/RAG developers, and DBAs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon OpenSearch Service](https://amazon.com)** | Managed AWS service for deploying and scaling dedicated OpenSearch clusters with UltraWarm/Cold storage tiers, k-NN vector search, and isolated master/data nodes. | Starts at ~$0.02–$0.04/hr (~$15–$30/mo) for `t2.micro.search` / `t3.small.search` (+ ~$0.11/GB-mo EBS); Serverless starts at $0.24/OCU-hr. | 12-month AWS Free Tier: 750 instance-hrs/mo (`t2.small.search` or `t3.small.search`, Single-AZ) + 10 GB/mo EBS storage. | ~$2.71T–$2.81T market cap (~$717B–$797B annual revenue) |
| **[MongoDB Atlas Dedicated Search Nodes](https://mongodb.com)** | Dedicated, isolated compute infrastructure in MongoDB Atlas running Apache Lucene separately from core operational database nodes to scale full-text and vector search independently. | Paid add-on on M10+ clusters; requires min 2 dedicated search nodes (starting at `S20` tier, billed hourly per node). | Dedicated Search Nodes not supported on free tier. M0 Free cluster (shared) allows max 3 search/vector indexes, 3 KB index def, 512 MB storage. | ~$20B–$27B market cap (~$2.46B–$2.5B annual revenue) |
| **[Elastic Cloud (Managed Elasticsearch)](https://elastic.co)** | Hosted distributed search and analytics platform providing dedicated coordinating, ingest, and data compute nodes for full-text search, observability, and hybrid vector retrieval. | Hosted Standard tier starts at ~$99/mo; Serverless starts at ~$24+/mo ($0.047/GB-mo retained + VCUs). | 14-day free trial (no credit card required); 7-day free trial via AWS Marketplace. | ~$8.1B–$8.8B market cap (~$1.74B annual revenue) |
| **[Algolia](https://algolia.com)** | Hosted Search-as-a-Service platform delivering sub-20ms typo-tolerant search, faceted filtering, AI re-ranking, and global edge replication offloaded from primary databases. | Grow PAYG starts at $0/mo base, then $0.50/1,000 extra search requests & $0.40/1,000 extra records; Grow Plus $1.75/1,000 requests. | Forever-free Build plan: 10,000 search requests/mo, 50,000 records, 5,000 AI recs/mo, 1 GB index size, 10 KB max record size. | $2.25B valuation (~$250M est. ARR) |
| **[Pinecone](https://pinecone.io)** | Serverless and pod-based managed vector search database offering dedicated compute/storage isolation, sparse-dense hybrid search, and low-latency metadata filtering. | Builder plan starts at $20/mo; Standard serverless starts at $50/mo minimum usage fee; Enterprise starts at $500/mo min. | Forever-free Starter plan: 2 GB storage, 5 serverless indexes, 100 namespaces/index, 1M RUs/mo, 2M WUs/mo (AWS `us-east-1` only). | $750M valuation ($138M total funding) |
| **[Qdrant Cloud](https://qdrant.tech)** | Managed cloud service for the Qdrant vector search engine offering dedicated compute nodes, distributed sharding, binary quantization, and hybrid sparse+dense retrieval. | Standard usage-based clusters start at ~$60–$120/mo depending on CPU, RAM, and disk sizing. | Forever-free single-node cluster: 1 GB RAM, 4 GB disk storage, 0.5 vCPU (no HA or SLA). | ~$293M est. valuation ($87.8M total funding) |
| **[Weaviate Cloud (WCD)](https://weaviate.io)** | Managed AI-native vector and hybrid search database service providing dedicated compute clusters, multi-tenancy isolation, and built-in BM25 + vector fusion. | Flex plan starts at $45/mo (pay-as-you-go); Premium plan starts at ~$400/mo base minimum. | Forever-free Sandbox: 1 cluster, 100,000 objects, 1 GB RAM, 10 GB disk, 1 collection (3 tenants), 2,000 embedding reqs/day. | ~$200M valuation ($67.7M total funding) |
| **[Vespa Cloud](https://vespa.ai)** | Managed big-data serving engine designed for real-time hybrid search, tensor evaluation, recommendation systems, and multi-stage ML ranking over billion-document datasets. | Resource-based pricing (compute, memory, storage, GPU) across Startup, Basic, Commercial, and Enterprise plans. | Free trial with $300 in usage credits (no credit card required; app stops when credits run out). | ~$124M est. valuation ($31M Series A) |
| **[Meilisearch Cloud](https://meilisearch.com)** | Fully managed cloud platform for Meilisearch providing dedicated search instances, automated updates, analytics, and hybrid semantic/keyword search APIs. | Starts at ~$14.88–$20/mo (XS instance tier + base resource/disk costs). | 14-day free trial (no credit card required); no permanent free cloud tier. | ~$60M est. valuation ($22M total funding) |
| **[Typesense Cloud](https://typesense.org)** | Managed cloud service for Typesense offering dedicated, globally distributed RAM-optimized search clusters with zero-ops scaling and sub-50ms instant search. | Starts at ~$0.03–$0.045/hr (~$21.60–$32/mo) for 0.5 GB RAM / 2 Burst vCPUs. | One-time free allowance: 720 node-hours (~30 days) on 0.5 GB RAM / 2 vCPU cluster + 10 GB outbound bandwidth. | Bootstrapped ($0 VC funding), >$10M ARR |



## Open-Source GitHub Projects



- **[OpenSearch](https://github.com)**  

  Community-driven, Apache 2.0-licensed distributed search and analytics engine forked from Elasticsearch supporting dedicated master, data, ingest, and ML compute nodes.



- **[Vespa](https://github.com)**  

  High-performance open-source engine for low-latency computation over large datasets, combining lexical BM25 search, approximate nearest-neighbor vector search, and real-time ML ranking.



- **[Meilisearch](https://github.com)**  

  Lightning-fast, open-source search engine written in Rust featuring out-of-the-box typo tolerance, prefix search, faceted filtering, and hybrid vector search as a self-hosted Algolia alternative.



- **[Typesense](https://github.com)**  

  Fast, typo-tolerant open-source search engine built in C++ engineered for instant search-as-you-type experiences with Raft-based high availability and low operational overhead.



- **[Qdrant](https://github.com)**  

  High-performance open-source vector and hybrid search engine written in Rust featuring custom payload-aware HNSW indexes, sparse vector BM25 support, and distributed cluster mode.



- **[Weaviate](https://github.com)**  

  Open-source vector and hybrid search database written in Go combining inverted BM25 indexes with HNSW vector graphs and modular generative/reranking pipelines.



- **[Milvus](https://github.com)**  

  Cloud-native open-source distributed vector search engine featuring disaggregated compute/storage nodes (Query Nodes, Data Nodes, Index Nodes) for billion-scale similarity search.



- **[Apache Solr](https://github.com)**  

  Battle-tested, enterprise open-source search platform built on Apache Lucene offering distributed indexing (SolrCloud), faceted navigation, geospatial search, and dense vector retrieval.



- **[Manticore Search](https://github.com)**  

  Ultra-fast open-source C++ search engine and columnar database supporting real-time inverted indexes, full-text ranking, vector search, and MySQL wire-protocol compatibility.



- **[Quickwit](https://github.com)**  

  Cloud-native open-source search and log analytics engine written in Rust with decoupled compute and stateless search nodes querying directly over Amazon S3 and object storage.



- **[ParadeDB (`pg_search`)](https://github.com)**  

  Open-source PostgreSQL extension powered by Rust and Tantivy that turns dedicated Postgres read replicas into high-speed BM25 full-text and hybrid search nodes.



- **[Tantivy](https://github.com)**  

  Full-text search engine library written in Rust inspired by Apache Lucene, used to build custom, low-overhead dedicated search microservices and embedded engines.



- **[Apache Lucene](https://github.com)**  

  Foundational open-source Java search engine library powering inverted indexes, BM25 scoring, BKD trees, and HNSW vector graphs behind Elasticsearch, OpenSearch, and Solr.



- **[ZincSearch](https://github.com)**  

  Lightweight, single-binary open-source search engine written in Go with a React UI and Elasticsearch-compatible ingestion APIs for low-footprint full-text search.



- **[Sonic](https://github.com)**  

  Fast, lightweight, schema-less open-source search backend written in Rust designed for instant identifier/autocomplete lookups with minimal RAM usage.



- **[Bleve](https://github.com)**  

  Modern open-source full-text search and indexing library written in Go supporting faceted search, geospatial queries, and pluggable key-value storage engines.



- **[Xapian](https://github.com)**  

  Mature, open-source probabilistic information retrieval library written in C++ supporting ranked keyword search, boolean operators, and synonym expansion.



- **[Sphinx Search](https://github.com)**  

  Classic open-source full-text search server engineered to provide fast, relevant text search directly over SQL databases (MySQL, PostgreSQL) via SphinxQL.



- **[pgvector & pg_textsearch (PostgreSQL)](https://github.com)**  

  Open-source PostgreSQL extensions enabling dedicated Postgres search replicas to execute HNSW vector similarity and hybrid full-text queries alongside relational filters.



- **[LanceDB](https://github.com)**  

  Open-source developer-friendly vector and full-text search database built on the columnar Lance format for zero-copy disk/object-storage retrieval.



### Additional Strong Open-Source Options



- **[Marqo](https://github.com)** — Open-source tensor search engine built on Vespa/OpenSearch that handles end-to-end multimodal (text + image) embedding generation and retrieval.

- **[Chroma](https://github.com)** — Open-source AI-native embedding and full-text search database designed for fast local and distributed RAG pipelines.

- **[RediSearch (Redis Stack / Valkey Search)](https://github.com)** — High-throughput in-memory secondary indexing, full-text search, and vector similarity engine running on dedicated Redis/Valkey nodes.

- **[FlexSearch](https://github.com)** — High-speed, zero-dependency open-source full-text search library for JavaScript/Node.js edge nodes and browser search indexes.

- **[Whoosh](https://github.com)** — Pure-Python open-source full-text indexing and searching library for lightweight embedded search tools.
