# Awesome-Graph-Analytics

## Top Graph Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Graph Databases, Network Analysis & Self-Hosted Graph Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Graph Analytics**. These tools model data as nodes and edges—then run algorithms like centrality, community detection, and pathfinding—to answer questions that are awkward in relational tables: who influences whom, what is the shortest route, which clusters exist, and where are the chokepoints in a network.

**Examples** include Neo4j Aura, TigerGraph Savanna, Amazon Neptune, ArangoGraph, Memgraph, Elastic Graph, Linkurious, Cambridge Intelligence, Kineviz, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine and algorithm layers**. **Neo4j Community Edition** is the most widely adopted graph database (GPLv3)—the core of the Neo4j ecosystem, with openCypher, native language drivers, and 20+ graph algorithms available under open licenses . **Memgraph Community Edition** is source-available and free forever—full in-memory graph database with ACID transactions, Cypher, vector search, and the MAGE algorithm library . **ArangoDB Community Edition** is free for non-production use—graph-native multimodel engine with AQL, limited to 100 GiB data . **GraphNexus** is an AGPL-3.0 Python framework that transforms any tabular dataset into a graph structure with Louvain community detection and 3D visualization . The gap versus SaaS is **managed operations, enterprise-scale clustering, and production SLAs**—Neo4j Aura Graph Analytics bills **$0.40/GB/hour** for serverless graph algorithms [citation:1], while self-hosted engines require you to operate the cluster and manage scaling yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Neo4j Aura Graph Analytics](https://neo4j.com/)**  
  **Serverless graph analytics with zero ETL**—runs graph algorithms in on-demand sessions without moving data; pay only for what you use at **$0.40/GB/hour** [citation:1]. **AuraDB** managed graph database: **Professional from $0.09/GB**, **Business Critical from $0.20/GB** [citation:15]. **Available in every Aura tier**—no cost on Free, session limits vary by tier [citation:15]. **Best for**: teams already on Neo4j wanting serverless graph algorithm execution without operating infrastructure—accepting that **self-managed Enterprise Edition requires a commercial license** [citation:15].

- **[TigerGraph Savanna](https://www.tigergraph.com/)**  
  **Cloud-native graph platform with published per-GB pricing**—**Savanna $45/GB/month** (24-7 service, US/Tier 1); **Savanna Business Critical $126/GB/month** (multi-zone, 99.95% uptime) [citation:2]. **Storage $0.025/GB/month**, fully elastic [citation:2]. **Free trial**: $0/GB/month for 24-7 service, up to 32 vCPUs and 256 GB RAM per workspace [citation:2]. **Enterprise**: per-hour instance pricing from **$1.00/hour** (TG-00, 2 CPU/16 GB) to **$256/hour** (TG-64, 512 CPU/4096 GB) [citation:2]. **Savanna region factors**: London 1.125×, Sydney 1.125×, Sao Paulo 1.375× [citation:2]. **Best for**: teams wanting a high-performance graph platform with published pricing and a free trial—accepting per-GB pricing that scales with graph size.

- **[Amazon Neptune](https://aws.amazon.com/neptune/)**  
  **Managed graph database with Standard and I/O-Optimized configurations**—**Neptune Standard** charges for instances, storage (**$0.10/GB/month**), and per-request I/O (**$0.20/million requests**) [citation:13]. **Neptune I/O-Optimized** charges only for instances and storage (**$0.225/GB/month**), with **zero I/O charges**—saves up to **40%** for I/O-intensive workloads [citation:13]. **Example**: db.r5.large at **$0.348/hour** = **$250.56/month**; 50 GB storage at $0.10/GB = **$5/month**; 200M I/Os at $0.20/million = **$40/month** [citation:13]. **Free tier**: 750 hours db.t3.medium or db.t4g.medium, 10M I/O requests, 1 GB storage, 1 GB backup for 30 days [citation:13]. **Best for**: AWS-native teams needing managed graph infrastructure—accepting that Neptune has **no built-in OWL reasoner** and is AWS-only.

- **[ArangoGraph (Managed Service)](https://arango.ai/)**  
  **Fully managed graph database-as-a-service**—**ArangoGraph Committed** for an A32 OneShard deployment in us-east-1: **$60,000/year** [citation:14]. **Private Offer Pricing** customized by use case—public offers listed are not fulfilled; contact cloud-sales@arangodb.com [citation:14]. **Best for**: enterprises wanting managed ArangoDB with private pricing—accepting that public pricing is not available.

- **[Memgraph Cloud](https://memgraph.com/)**  
  **Managed Memgraph with memory-based pricing**—Enterprise Edition priced on **graph data only**, vector indexes unlimited and don't count toward license [citation:9]. **All-inclusive**: unlimited queries, unlimited compute, unlimited replicas, full MAGE algorithm library [citation:9]. **Lore** (workspace): **Free** one seat, one device; **Team $49/month/seat** (annual) or **$59 monthly** [citation:9]. **Best for**: teams wanting a managed in-memory graph database with predictable memory-based pricing—accepting that Enterprise pricing is contact-sales.

- **[Elastic Graph](https://www.elastic.co/)**  
  **Graph analytics within Elasticsearch**—graph exploration and relationship analysis over indexed data. **Best for**: Elastic-centric teams wanting graph capabilities without a separate graph database—accepting that it is graph *exploration*, not a full graph database with traversal algorithms.

- **[Linkurious](https://linkurious.com/)**  
  **Graph intelligence platform for investigators and analysts**—multi-database connectivity (Neo4j, Amazon Neptune, Azure Cosmos DB, Memgraph, Google Spanner Graph), no-code query builder, and visual network exploration. **Best for**: investigators needing multi-database graph exploration with no-code query building—accepting per-user enterprise pricing.

- **[Cambridge Intelligence](https://cambridge-intelligence.com/)**  
  **Graph visualization SDKs**—KeyLines (JavaScript) and ReGraph (React) for building custom graph visualization applications. **Best for**: developers wanting embeddable graph visualization components—accepting that it is a visualization library, not a graph database.

- **[Kineviz](https://kineviz.com/)**  
  **Graph visualization and analytics platform**—GraphXR for visual graph exploration and analysis. **Best for**: analysts wanting visual graph exploration with analytics—accepting commercial licensing.

## Open-Source GitHub Projects

- **[Neo4j Community Edition](https://github.com/neo4j/neo4j)**  
  **The most widely adopted graph database**—**GPLv3 licensed**, the core of the Neo4j ecosystem [citation:7]. **Capabilities**: native graph storage with index-free adjacency, Cypher query language, ACID transactions. **Open ecosystem**: openCypher (Apache 2.0), native drivers for Java/JavaScript/Python/.NET/Go (Apache 2.0), **Graph Algorithms library (GPLv3)** with 20+ iterative algorithms for communities, centrality, similarities and paths, and **APOC Library (Apache 2.0)** with hundreds of procedures [citation:7]. **Critical licensing boundary**: **Enterprise Edition is commercially licensed**—source code for Enterprise-only features is no longer published on GitHub [citation:7]. **Best for**: teams wanting the most mature open-source graph database with broad ecosystem support—accepting that clustering, online backups, and enterprise features require a commercial license.

- **[Memgraph Community Edition](https://github.com/memgraph/memgraph)**  
  **Free, forever, source-available in-memory graph database**—full in-memory graph database with **ACID transactions and on-disk persistence**, **high-availability replication**, **Cypher** query language, **stream connectors** (Kafka, Pulsar, Redpanda), **vector search**, and the **MAGE algorithm library** [citation:9]. **Community support** via Discord [citation:9]. **Best for**: developers wanting a high-performance in-memory graph database with Cypher and vector search—accepting source-available licensing (not OSI open source).

- **[ArangoDB Community Edition](https://github.com/arangodb/arangodb)**  
  **Graph-native multimodel database—free for non-production use**—graph, document, key-value, vector, and search queried with **one language, AQL** [citation:4]. **Licensing**: **BSL 1.1** for version 3.12 and future versions—**free for non-production use**, with an **Additional Use Grant** allowing production deployment **as long as you are not creating a commercial derivative work or offering it in a commercial product/application/service** (e.g., commercial DBaaS, SaaS, Embedded or Packaged Distribution/OEM) [citation:10]. **Change Date**: **four years**, **Change License**: Apache 2.0 [citation:10]. **Community Edition limited to 100 GiB of data** [citation:4]. **Best for**: teams wanting a multimodel graph database for internal production use—accepting that commercial redistribution requires an OEM agreement.

- **[GraphNexus](https://pypi.org/project/graphnexus-core/)**  
  **Agnostic framework transforming tabular data into graph structures**—**AGPL-3.0-or-later** [citation:6]. **Capabilities**: ingests any CSV/JSON; **Louvain** (default) or **Leiden** community detection; **interactive 3D WebGL visualization** with real-time filtering, role-based coloring, and critical path highlighting; **structural intelligence** classifying Global Brokers, Local Hubs, Super-Spreaders, and Peripheral nodes via betweenness/closeness centrality; **pathfinding engine** for shortest-path tracing; **metrics export** to CSV [citation:6]. **Local-first and secure**: no external API calls—all processing on your machine [citation:6]. **Best for**: analysts and researchers wanting a local-first graph analytics framework with community detection and 3D visualization—accepting that it is a newer project (v0.6.0) with a smaller community.

### Additional Strong Open-Source Options

- **Apache TinkerPop** — Open-source graph computing framework with Gremlin query language—the standard interface for graph databases and analytics engines. **Best for**: teams wanting vendor-neutral graph traversal with Gremlin.
- **NetworkX** — Python library for complex networks—graph creation, manipulation, and analysis with algorithms for centrality, clustering, and shortest paths. **Best for**: Python developers wanting graph analytics without a database—accepting that it is in-memory and not a persistent graph store.
- **Graph-tool** — Efficient Python module for manipulation and statistical analysis of graphs—performance comparable to C/C++ thanks to Boost and template metaprogramming. **Best for**: researchers needing high-performance graph analysis in Python.

**Frameworks for building custom systems**: For **the most mature open-source graph database with broad ecosystem support**, **Neo4j Community Edition** provides GPLv3 licensing, openCypher, native drivers, and the Graph Algorithms library—accepting that Enterprise features require a commercial license [citation:7]. For **high-performance in-memory graph with Cypher and vector search**, **Memgraph Community Edition** is free forever—accepting source-available licensing [citation:9]. For **multimodel graph/document/key-value/search with AQL**, **ArangoDB Community Edition** is free for non-productive use—accepting that commercial redistribution requires an OEM agreement [citation:4][citation:10]. For **local-first graph analytics with community detection and 3D visualization**, **GraphNexus** transforms any tabular dataset into a graph structure—accepting that it is a newer project [citation:6]. **No open-source project matches Neo4j Aura Graph Analytics' serverless pay-per-GB-hour model** or **TigerGraph Savanna's published per-GB pricing with 99.95% uptime SLA**—those are commercial managed services [citation:1][citation:2].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Graph databases vs. graph analytics frameworks are distinct**: **Neo4j**, **Memgraph**, and **ArangoDB** are **graph databases**—they store and query persistent graph data . **GraphNexus** and **NetworkX** are **graph analytics frameworks**—they analyze graph structures but are not persistent databases . **Neo4j Aura Graph Analytics** is a **serverless analytics service**—it runs algorithms on graph data without operating a database cluster [citation:1]. These solve different problems and are often combined.
- **Licensing varies significantly**: **Neo4j Community Edition is GPLv3**—Enterprise Edition is commercially licensed [citation:7]. **Memgraph Community Edition is source-available**—free forever but not OSI open source [citation:9]. **ArangoDB Community Edition is BSL 1.1**—free for non-production use, with a four-year conversion to Apache 2.0 [citation:10]. **GraphNexus is AGPL-3.0** [citation:6]. Verify license compatibility before embedding any engine in a distribution model.
- **TigerGraph Savanna pricing is per-GB/month**: **$45/GB/month** for standard, **$126/GB/month** for Business Critical [citation:2]. **Region factors** apply (London 1.125×, Sao Paulo 1.375×) [citation:2]. **Storage $0.025/GB/month** is separate [citation:2]. Model total cost against your graph size and region.
- **Amazon Neptune Standard vs. I/O-Optimized**: Standard charges **$0.20/million I/Os**; I/O-Optimized charges **$0.225/GB/month storage** with **zero I/O charges**—saves up to **40%** for I/O-intensive workloads [citation:13]. Choose based on your I/O spend as a percentage of total Neptune spend.
- **ArangoGraph public pricing is not available**: **Private Offer Pricing** is customized by use case—public offers listed are not fulfilled; contact cloud-sales@arangodb.com [citation:14]. The **$60,000/year** committed price is for an A32 OneShard deployment in us-east-1 [citation:14].
- **Neo4j Aura Graph Analytics is available in every Aura tier**: No cost on Free, with session limits that vary by tier [citation:15]. **AuraDB Professional from $0.09/GB**, **Business Critical from $0.20/GB** [citation:15].

---

**Made for data architects, graph engineers, and analysts evaluating graph analytics and graph database infrastructure.**  
Let's make graph analytics choices more open, licensing-aware, and honestly scoped.
