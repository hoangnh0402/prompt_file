# CONTEXT
Refer to the Project Overview in the previous prompt. We are building the Infrastructure and Edge Layer now.

# TASK 2: INFRASTRUCTURE & SIMULATOR

## Step 2.1: Docker Compose
Create `docker-compose.yml` at root level to spin up:
1. `mongodb`: Latest image, expose port 27017.
2. `redis`: Alpine image, expose port 6379.
3. `rabbitmq`: Management image, ports 5672 & 15672.
4. `nginx` (Optional): To serve static JSON files exported from Edge Simulator.

## Step 2.2: Edge Simulator (Python)
In `/edge-simulator`, create a Python script `simulator.py` that:
1. Connects to RabbitMQ.
2. Simulates 3 data sources:
   - **Sensor:** {id, type: "temp", value: random(20-40), timestamp}.
   - **CameraAI:** {id, type: "ai-detect", object: "fire/person", confidence: 0.9, timestamp}.
   - **UserLog:** {id, type: "app-log", action: "login", timestamp}.
3. Pushes these JSON messages to RabbitMQ queue `edge_data_queue` continuously (sleep 0.5s).

## Step 2.3: Edge Exporter (Python)
In `/edge-simulator`, create `exporter.py` that:
1. Runs every 10 seconds.
2. Consumes all messages currently in `edge_data_queue`.
3. Batches them into a JSON file named `data_batch_{timestamp}.json`.
4. Saves to a shared volume folder `./edge-storage`.

## Requirement
- Create a `Dockerfile` for the python simulator.
- Ensure `requirements.txt` has `pika` (for RabbitMQ).