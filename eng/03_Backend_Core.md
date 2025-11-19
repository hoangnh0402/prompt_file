# CONTEXT
Infrastructure is ready. Now we build the Core Backend in Spring Boot 3.3.1 (Java 17).

# TASK 3: BACKEND CORE LOGIC

## Step 3.1: Spring Boot Setup
Initialize the Spring Boot application in `/backend`:
- Dependencies: Spring Web, Spring Data MongoDB, Spring Data Redis, Lombok, Scheduler.
- `application.properties`: Config connection to Mongo, Redis (use service names from docker-compose).

## Step 3.2: ML Service (Simple)
In `/ml-service`:
- Create a simple Flask API (`app.py`) that accepts data JSON.
- Logic:
  - IF content contains "fire" OR "accident" -> Return label "HOT".
  - IF type is "sensor" -> Return label "WARM".
  - ELSE -> Return label "COLD".
- Dockerize this service.

## Step 3.3: Data Ingestion & Processing (Java)
Implement `DataIngestionService.java`:
1. Use `@Scheduled(fixedRate = 10000)` to scan the shared folder `./edge-storage` (mounted via Docker).
2. Read new JSON files.
3. Call the ML Service API to get the label (HOT/WARM/COLD).

## Step 3.4: Tiering Logic
Implement `DataRoutingService.java`:
- **HOT Data:** Save to Redis immediately + Save to MongoDB collection `data_hot`. Print "ALERT!" to console.
- **WARM Data:** Save to MongoDB collection `data_warm`.
- **COLD Data:** Save to MongoDB collection `data_cold`.

## Constraint
- Ensure proper Error Handling (try-catch).
- Use specific Java classes (DTOs) for Data inputs.