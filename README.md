Developed a high-performance backend banking system for processing real-time transaction streams using Java, Spring Boot, and Apache Kafka.

🛠️ Key Technical "Cracks" & Solutions
Kafka Ingestion: Implemented a KafkaConsumer to process transaction messages from the trader-updates topic.

Database Fix: Resolved a critical H2 reserved keyword error by reconfiguring the datasource to bypass the "USER" keyword.

REST Integration: Integrated an external Incentive API using RestTemplate to enrich transactions with real-time bonuses.

API Development: Exposed a custom REST Controller to allow real-time account balance queries.

💻 Tech Stack
Core: Java 17, Spring Boot, Spring Data JPA

Messaging: Apache Kafka

Database: H2 (In-memory)

Build: Maven
