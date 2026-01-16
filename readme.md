# 🚀 Flink E-Commerce Realtime Streaming Analytics

This project is an **end-to-end real-time e-commerce streaming analytics pipeline** built using **Apache Kafka, Apache Flink, PostgreSQL, Elasticsearch, Kibana, Docker**, with **Java and Python**.

The system simulates live transaction data, processes it in real time, performs multiple aggregations, stores results in databases, and visualizes them through real-time dashboards.

---

## 🏗️ System Architecture

![System Architecture](images/architecture.jpg)

```
Python (Transaction Generator)
        ↓
      Kafka
        ↓
 Apache Flink (Streaming Processing)
        ↓
 ┌────────────────┬─────────────────┐
 │ PostgreSQL     │ Elasticsearch   │
 │ Aggregations   │ Search & Index  │
 └────────────────┴─────────────────┘
                         ↓
                      Kibana
                (Realtime Dashboard)
```

![System Architecture](images/dashboard.jpg)

---

## 🧰 Tech Stack

- **Python** – synthetic transaction data generation
- **Apache Kafka** – real-time message broker
- **Apache Flink (Java)** – stream processing and aggregation
- **PostgreSQL** – relational storage for aggregated metrics
- **Elasticsearch** – real-time indexing and analytics
- **Kibana** – real-time dashboards and visualization
- **Docker & Docker Compose** – containerized infrastructure

---

## 📁 Project Structure

```
.
├── main.py                     # Python Kafka producer (data generator)
├── docker-compose.yml          # Kafka, Zookeeper, Postgres, Elasticsearch, Kibana
├── pom.xml                     # Maven configuration for Flink project
├── src/main/java
│   ├── Deserializer
│   │   └── JSONValueDeserializationSchema.java
│   ├── Dto
│   │   ├── Transaction.java
│   │   ├── SalesPerCategory.java
│   │   ├── SalesPerDay.java
│   │   └── SalesPerMonth.java
│   ├── FlinkCommerce
│   │   └── DataStreamJob.java   # Main Flink streaming job
│   └── utils
│       └── JsonUtil.java
├── resources
│   └── log4j2.properties
└── README.md
```

---

## 🔄 Data Flow

### 1️⃣ Data Generation (Python)
- Uses `faker` to generate realistic e-commerce transactions
- Publishes JSON messages to Kafka topic `financial_transactions`

### 2️⃣ Kafka
- Acts as the streaming backbone
- Buffers transaction events for Flink consumption

### 3️⃣ Apache Flink (Java)
Flink consumes Kafka streams and performs:
- Raw transaction ingestion
- Aggregations:
  - Sales per category (daily)
  - Sales per day
  - Sales per month
- Writes:
  - Aggregated results to PostgreSQL
  - Raw transactions to Elasticsearch

### 4️⃣ PostgreSQL
Stores structured aggregated data:
- `transactions`
- `sales_per_category`
- `sales_per_day`
- `sales_per_month`

### 5️⃣ Elasticsearch + Kibana
- Indexes transaction data
- Enables real-time dashboards
- Supports reindexing with timestamp fields

---

## 📊 Realtime Dashboards (Kibana)

Visualizations include:
- Total transaction count
- Currency distribution (USD / GBP)
- Product category market share
- Payment method distribution
- Top brands by total sales
- Time-based sales trends

Dashboards update continuously as new Kafka events arrive.

---

## ▶️ How to Run

### 1. Start Infrastructure
```bash
docker compose up -d
```

### 2. Produce Data
```bash
python main.py
```

### 3. Run Flink Job
```bash
mvn clean package
flink run target/FlinkCommerce-1.0-SNAPSHOT.jar
```

### 4. Access Services

- Flink Dashboard: http://localhost:8081
- Kibana: http://localhost:5601
- Elasticsearch: http://localhost:9200
- PostgreSQL: localhost:5432

---

## 🧠 Key Learning Outcomes

- End-to-end real-time data pipeline design
- Kafka → Flink → Database / Search Engine integration
- Stateful stream processing with Flink
- JDBC & Elasticsearch sinks in Flink
- Dockerized big data infrastructure
- Real-time analytics and visualization

---

## 📌 Notes

- `.idea/` directory is IDE-specific and can be safely removed or ignored
- Project supports local development on macOS
- Designed for learning and portfolio demonstration purposes

---
