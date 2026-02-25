# 🏦 Sentinel-Bank: 4-Node Distributed Fraud & AML Shield
**A High-Availability Big Data Ecosystem for Real-Time Financial Intelligence**

[![Architecture](https://img.shields.io/badge/Architecture-Master--Slave%20Cluster-blueviolet)](#)
[![Stack](https://img.shields.io/badge/Stack-Kafka%20|%20Spark%20|%20HBase%20|%20Hive-gold)](#)
[![Security](https://img.shields.io/badge/Domain-Fraud%20&%20AML-red)](#)

### 🚀 The Architectural Vision
In modern finance, milliseconds determine the difference between a secured transaction and a catastrophic breach. **Sentinel-Bank** is a distributed "Banking Brain" architected on a **4-node integrated cluster** (1 Master, 3 Slaves). The system is engineered to ingest millions of transactions via Kafka, process them in parallel using Spark Streaming, and apply multi-layered security logic to detect Fraud, Money Laundering (AML), and Credit risk in real-time.

---

### 🧠 The Distributed Intelligence Matrix
The system utilizes a **Master-Slave coordination model** to ensure fault tolerance and parallel processing power.

#### 🏗️ Cluster Configuration
* **Master Node (NameNode/Resource Manager)**: Orchestrates the cluster, manages the metadata, and assigns tasks via **Zookeeper**.
* **3x Slave Nodes (DataNodes/NodeManagers)**: Execute parallel Spark jobs, store distributed data blocks, and handle high-frequency NoSQL lookups.

---

### 🛡️ Core Security Pillars

#### 1. Real-Time Fraud Shield
* **Velocity Trap**: Flags accounts exceeding a threshold of 5 transactions per 60 seconds.
* **Impossible Travel Alert**: Utilizes geospatial logic to flag transactions occurring in distant cities faster than physical travel allows.
* **High-Value Deviation**: Automatically flags transactions exceeding 3x the user’s 30-day rolling average.

#### 2. Anti-Money Laundering (AML) Layer
* **Smurfing Detection**: Identifies "structuring"—multiple deposits strategically placed under $10,000 to avoid regulatory reporting.
* **Layering Tracker**: Identifies money-mule patterns where funds are immediately split and transferred to multiple downstream accounts.

#### 3. Credit & Loan Intelligence
* **Dynamic Credit Scoring**: Daily batch updates to user scores based on spending habits archived in **Apache Hive**.
* **ML Risk Predictor**: A Spark MLlib model that classifies loan applicants as "Low Risk" or "High Risk" based on historical performance.

---

### 🛠️ The Integrated Big Data Stack
| Layer | Technology | Role in 4-Node Cluster |
| :--- | :--- | :--- |
| **Ingestion** | **Apache Kafka** | The "Nerve System" receiving raw transaction streams. |
| **Processing** | **Apache Spark** | The "Brain" running on all Slaves to process data in parallel. |
| **NoSQL Storage** | **Apache HBase** | "Short-term Memory" for sub-second live data lookups. |
| **Data Warehouse** | **Apache Hive** | "Long-term Memory" for historical logs and ML training. |
| **Coordination** | **Zookeeper** | The "Manager" maintaining cluster synchronization and state. |

---

### 📊 System Design Diagram
```mermaid
graph TD
    Source[Transaction Stream] --> Kafka{Apache Kafka}
    Kafka --> Spark[Spark Streaming Cluster]
    
    subgraph "4-Node Cluster"
        Master[Master Node: Zookeeper/NameNode]
        Slave1[Slave 1: Spark/DataNode]
        Slave2[Slave 2: Spark/DataNode]
        Slave3[Slave 3: Spark/DataNode]
    end
    
    Spark --> HBase[(HBase: Live Fraud Data)]
    Spark --> Hive[(Hive: Historical Archive)]
    
    HBase --> UI[Streamlit/Flask Dashboard]
    Hive --> ML[MLlib Risk Modeling]
