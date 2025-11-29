# Simple project for interacting with kafka via Rust

Start docker services
`docker compose up -d`

To run console consumer to see messages being produced. Run inside the kafka container:

1. `cd /opt/kafka`
2. `./bin/kafka-console-consumer.sh --topic requests --bootstrap-server localhost:9092`
