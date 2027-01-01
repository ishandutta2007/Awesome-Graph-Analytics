<p align="center">
  <img src="assets/banner.svg" alt="Awesome Graph Analytics — Curated Graph Databases, Network Analysis, and SaaS Platforms" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🕸️ Awesome Graph Analytics

## 🚀 Top Graph Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Graph Databases, Network Analysis & Self-Hosted Graph Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Graph Analytics**. These tools model data as nodes and edges—then run algorithms like centrality, community detection, and pathfinding—to answer questions that are awkward in relational tables: who influences whom, what is the shortest route, which clusters exist, and where are the chokepoints in a network.

**Examples** include Neo4j Aura, TigerGraph Savanna, Amazon Neptune, ArangoGraph, Memgraph, Elastic Graph, Linkurious, Cambridge Intelligence, Kineviz, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine and algorithm layers**. **Neo4j Community Edition** is the most widely adopted graph database (GPLv3)—the core of the Neo4j ecosystem, with openCypher, native language drivers, and 20+ graph algorithms available under open licenses . **Memgraph Community Edition** is source-available and free forever—full in-memory graph database with ACID transactions, Cypher, vector search, and the MAGE algorithm library . **ArangoDB Community Edition** is free for non-production use—graph-native multimodel engine with AQL, limited to 100 GiB data . **GraphNexus** is an AGPL-3.0 Python framework that transforms any tabular dataset into a graph structure with Louvain community detection and 3D visualization . The gap versus SaaS is **managed operations, enterprise-scale clustering, and production SLAs**—Neo4j Aura Graph Analytics bills **$0.40/GB/hour** for serverless graph algorithms [citation:1], while self-hosted engines require you to operate the cluster and manage scaling yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Hosted Graph Platforms](#️-saas--hosted-graph-platforms)
- [💻 Open-Source Graph Analytics & Databases](#-open-source-graph-analytics--databases)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global graph analytics and graph database market is estimated at **$3.5B–$4.0B** (growing at ~20%+ CAGR, accelerated by enterprise GraphRAG, fraud detection, and supply-chain intelligence). The sector is **moderately fragmented**: Neo4j leads pure-play graph databases, cloud hyperscalers (AWS Neptune) capture cloud-native workloads, and specialized vendors (Linkurious, Cambridge Intelligence, Kineviz) compete on investigation and visualization layers.

## ☁️ SaaS & Hosted Graph Platforms

| Platform | Description & Best For | Pricing | Free Tier Limit | Company Size (Rev / Val) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Neptune](https://aws.amazon.com/neptune/)** | Managed AWS graph database with Standard and I/O-Optimized configurations. **Best for:** AWS-native teams needing managed graph infrastructure. | **$0.348/hr** (`db.r5.large`, ~$250.56/mo) + $0.10/GB/mo storage | **30-day free trial**: 750 hrs `db.t3.medium`/`t4g.medium`, 10M I/O requests, 1 GB storage | **$100B+ ARR** (AWS) |
| **[Elastic Graph](https://www.elastic.co/)** | Graph exploration and relationship analysis over Elasticsearch indexed data. **Best for:** Elastic-centric teams wanting graph exploration without a separate graph DB. | **$99/mo** (Elastic Cloud Standard) | **14-day free trial** with full access to Search, ML, and Graph features | **$1.4B+ ARR** (NYSE: ESTC) |
| **[Neo4j Aura Graph Analytics](https://neo4j.com/)** | Serverless graph analytics with zero ETL; AuraDB managed graph database. **Best for:** Teams on Neo4j wanting serverless graph algorithm execution. | **$0.40/GB/hr** (Analytics); AuraDB Pro from **$0.09/GB/hr** | **Free forever**: 200k nodes, 400k relationships, 1 AuraDB instance | **$2B+ valuation** ($300M+ ARR) |
| **[TigerGraph Savanna](https://www.tigergraph.com/)** | Cloud-native distributed graph platform with published per-GB pricing. **Best for:** Teams needing high-performance analytics with predictable per-GB pricing. | **$45/GB/mo** (Savanna 24/7); **$126/GB/mo** (Business Critical) | **Free tier / trial**: $0/GB/mo for 24/7 service, up to 32 vCPUs & 256 GB RAM | **$500M est. valuation** ($30M+ ARR) |
| **[ArangoGraph](https://arango.ai/)** | Fully managed multi-model (graph, document, key-value, vector) DBaaS. **Best for:** Enterprises wanting managed ArangoDB with multi-model AQL queries. | **$60,000/yr** (Committed A32 OneShard in `us-east-1`) | **14-day free trial** on ArangoGraph Insights Platform | **$150M est. valuation** ($15M+ ARR) |
| **[Linkurious](https://linkurious.com/)** | Graph intelligence and investigation platform with no-code query builder. **Best for:** Investigators needing multi-DB visual exploration (Neo4j, Neptune, Memgraph). | **~$540/user/mo** (€490/user/mo, Enterprise Cloud) | **30-day free trial** for Enterprise & Cloud | **$20M acquisition** (~$4M ARR, acq. by Nuix) |
| **[Cambridge Intelligence](https://cambridge-intelligence.com/)** | Embeddable graph visualization SDKs (KeyLines for JS, ReGraph for React). **Best for:** Developers building custom graph visualization apps. | **$15,000+/yr** (est. annual commercial SDK subscription) | **21-day free trial** license with Playground & engineering support | **$15M–$20M est. rev** |
| **[Memgraph Cloud](https://memgraph.com/)** | Managed in-memory graph database with Cypher, vector search, and MAGE algorithms. **Best for:** Teams needing low-latency real-time graph streaming. | **$49/user/mo** (Lore Team); Enterprise from **$25,000/yr** | **Free forever** (Memgraph Lab/Lore: 1 seat, 1 device; Community Edition) | **$10M est. valuation** (~$4M ARR) |
| **[Kineviz](https://kineviz.com/)** | Visual graph exploration and 3D analytics platform (GraphXR). **Best for:** Analysts wanting visual graph exploration and spatial/3D network analysis. | **$99/user/mo** (est. commercial/Pro tier) | **Free Personal tier** / Docker trial for individual exploration | **$1.3M est. rev** |

## 💻 Open-Source Graph Analytics & Databases

Sorted descending by GitHub Stars_Count:

- **[Dgraph](https://github.com/dgraph-io/dgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white)](https://github.com/dgraph-io/dgraph/stargazers)  
  **Distributed GraphQL-native graph database**—designed for low-latency, high-throughput horizontal scaling with ACID transactions and native GraphQL/DQL queries. **Best for:** teams building distributed GraphQL-first graph backends.

- **[Neo4j Community Edition](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  **The most widely adopted graph database** (**GPLv3**)—native graph storage with index-free adjacency, Cypher query language, ACID transactions, openCypher, Graph Algorithms library, and APOC. **Best for:** teams wanting the most mature open-source graph database with broad ecosystem support.

- **[NetworkX](https://github.com/networkx/networkx)** [![GitHub_Stars](https://img.shields.io/github/stars/networkx/networkx?style=social&color=white)](https://github.com/networkx/networkx/stargazers)  
  **Python library for complex networks**—graph creation, manipulation, and analysis with algorithms for centrality, clustering, and shortest paths. **Best for:** Python developers and data scientists wanting in-memory graph analytics without a persistent database.

- **[ArangoDB Community Edition](https://github.com/arangodb/arangodb)** [![GitHub_Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  **Graph-native multi-model database** (**BSL 1.1**, free for non-production / internal use, up to 100 GiB)—unifies graph, document, key-value, vector, and search with **AQL**. **Best for:** teams wanting a multi-model graph database for internal production use.

- **[NebulaGraph](https://github.com/vesoft-inc/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/vesoft-inc/nebula?style=social&color=white)](https://github.com/vesoft-inc/nebula/stargazers)  
  **Distributed, linear-scaling graph database** (**Apache 2.0**)—built for ultra-large graphs with billions of vertices and trillions of edges, featuring nGQL (Cypher-like) and shared-nothing architecture. **Best for:** enterprises needing open-source horizontal scaling on massive graphs.

- **[JanusGraph](https://github.com/janusgraph/janusgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/janusgraph/janusgraph?style=social&color=white)](https://github.com/janusgraph/janusgraph/stargazers)  
  **Scalable distributed graph database** (**Apache 2.0**)—optimized for storing and querying graphs across multi-machine clusters with pluggable storage (Cassandra, HBase, ScyllaDB) and TinkerPop Gremlin support. **Best for:** JVM/Hadoop/Cassandra ecosystems.

- **[Memgraph Community Edition](https://github.com/memgraph/memgraph)** [![GitHub_Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers)  
  **Free, source-available in-memory graph database**—ACID transactions, Cypher, Kafka/Pulsar/Redpanda stream connectors, vector search, and the MAGE algorithm library. **Best for:** real-time streaming graph analytics with low-latency Cypher queries.

- **[Kùzu](https://github.com/kuzudb/kuzu)** [![GitHub_Stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers)  
  **Embeddable property graph database management system** (**MIT**)—built for query speed and scalability (the "DuckDB for graphs") with Cypher support and Python/Rust/Node.js bindings. **Best for:** embedded analytical graph workloads and local GraphRAG pipelines.

- **[Apache TinkerPop](https://github.com/apache/tinkerpop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/tinkerpop?style=social&color=white)](https://github.com/apache/tinkerpop/stargazers)  
  **Open-source graph computing framework** (**Apache 2.0**)—provides the **Gremlin** graph traversal language as a vendor-neutral standard across OLTP graph databases and OLAP graph processors. **Best for:** teams wanting vendor-neutral graph traversal.

- **[igraph](https://github.com/igraph/igraph)** [![GitHub_Stars](https://img.shields.io/github/stars/igraph/igraph?style=social&color=white)](https://github.com/igraph/igraph/stargazers)  
  **High-performance network analysis library** (**GPLv2**)—written in C with bindings for Python, R, and Mathematica for fast community detection, centrality, and motif analysis. **Best for:** researchers needing C-speed network analysis in Python or R.

- **[GraphNexus](https://pypi.org/project/graphnexus-core/)** *(PyPI)*  
  **Local-first Python framework transforming tabular CSV/JSON data into graph structures** (**AGPL-3.0**)—Louvain/Leiden community detection, interactive 3D WebGL visualization, and centrality classification. **Best for:** analysts wanting local-first tabular-to-graph analytics.

**Frameworks for building custom systems**: For **the most mature open-source graph database with broad ecosystem support**, **Neo4j Community Edition** provides GPLv3 licensing, openCypher, native drivers, and the Graph Algorithms library—accepting that Enterprise features require a commercial license [citation:7]. For **high-performance in-memory graph with Cypher and vector search**, **Memgraph Community Edition** is free forever—accepting source-available licensing [citation:9]. For **multimodel graph/document/key-value/search with AQL**, **ArangoDB Community Edition** is free for non-productive use—accepting that commercial redistribution requires an OEM agreement [citation:4][citation:10]. For **local-first graph analytics with community detection and 3D visualization**, **GraphNexus** transforms any tabular dataset into a graph structure—accepting that it is a newer project [citation:6]. **No open-source project matches Neo4j Aura Graph Analytics' serverless pay-per-GB-hour model** or **TigerGraph Savanna's published per-GB pricing with 99.95% uptime SLA**—those are commercial managed services [citation:1][citation:2].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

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

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Graph-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Graph-Analytics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Graph Analytics**! If this curated list helped you evaluate graph databases or network analysis tools, please **star**, **fork**, and **share** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ff69b4?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)
