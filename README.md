# Kafka Docker Compose Setup

This project sets up a Kafka broker and Zookeeper using Docker Compose. It allows you to run Kafka locally for development and testing purposes.

## Prerequisites

- Docker installed on your system
- Docker Compose installed

## Services

1. **Zookeeper**:
   - Image: `confluentinc/cp-zookeeper:7.5.0`
   - Port: `2181`
   - Manages Kafka's distributed system.

2. **Kafka**:
   - Image: `confluentinc/cp-kafka:7.5.0`
   - Port: `9092`
   - Kafka broker for producing and consuming messages.

## Usage

### 1. Start the Services
Run the following command to start Kafka and Zookeeper:
```bash
docker-compose up -d
```

## Create a Kafka Topic
To create a topic named example-topic:
```bash
docker exec -it kafka kafka-topics --create --topic example-topic --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

##  Produce Messages
To send messages to the topic:
```bash
docker exec -it kafka kafka-console-producer --topic example-topic --bootstrap-server localhost:9092
```

## Consume Messages
To read messages from the topic:
```bash
docker exec -it kafka kafka-console-consumer --topic example-topic --bootstrap-server localhost:9092 --from-beginning
```

## Stop the Services
To stop and remove the containers:
```bash
docker-compose down
```

## Notes
- Ensure that no other services are using ports 2181 or 9092.
- Modify the docker-compose.yml file if you need to customize the configuration.

## Troubleshooting
- If Kafka fails to start, ensure Zookeeper is running and accessible on port 2181.
- Check logs for errors:
```bash
docker logs kafka
docker logs zookeeper
```

## License
This project is licensed under the MIT License.

