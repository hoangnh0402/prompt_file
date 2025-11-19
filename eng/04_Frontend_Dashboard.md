# CONTEXT
Backend is processing data. Now we need a Dashboard for the Jury to see.

# TASK 4: FRONTEND & API EXPOSURE

## Step 4.1: Backend API
Expose REST endpoints in Spring Boot (`Controller.java`):
- `GET /api/v1/data/hot`: Fetch latest alerts from Redis.
- `GET /api/v1/data/stats`: Return count of Hot/Warm/Cold data.
- `GET /api/v1/data/logs`: Search/Filter Warm/Cold data with pagination.
- `GET /api/v1/data/export`: Endpoint to return data as a downloadable JSON list.
- Enable CORS.

## Step 4.2: Nuxt.js Setup
Initialize Nuxt 3 project in `/frontend`.
- Use TailwindCSS for styling (quick and clean).

## Step 4.3: Dashboard Pages
Create a Dashboard page:
1. **Section 1 (Real-time):** Show "Latest Alerts" (HOT data) using a polling mechanism (call API every 2s) or WebSocket if possible.
2. **Section 2 (Stats):** A simple Pie Chart showing ratio of Hot/Warm/Cold data.
3. **Section 3 (Open Data Explorer):**
   - A table listing WARM/COLD data stored in DB with filter inputs.
   - **CRITICAL FEATURE:** Add a prominent **"Download JSON"** button above the table.
   - **Logic:** When clicked, it calls the export API or converts the current table data to a `.json` blob and triggers a browser download.
   - **Note:** This feature is mandatory to satisfy the "Open Data" competition criteria.

## Requirement
- Create a `Dockerfile` for Nuxt.js.
- Update `docker-compose.yml` to include backend and frontend services linked together.