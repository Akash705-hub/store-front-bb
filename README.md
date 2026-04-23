# store-front

This is a Vue.js storefront app that works with:
- `product-service`
- `order-service`
- `rabbitmq`

The frontend calls backend APIs through:
- Vue dev server middleware in local dev mode
- Nginx reverse proxy in container mode

## Prerequisites

- [Node.js](https://nodejs.org/en/download/) (Node 18/20 recommended)
- [npm](https://www.npmjs.com/)
- [Docker Desktop](https://docs.docker.com/get-docker/) (includes Docker Compose)

## Run Locally (Recommended for Development)

This mode gives hot reload while keeping backend services in Docker.

1. Start backend dependencies:

```bash
docker compose up -d
```

2. Create/update `.env` in project root:

```env
VUE_APP_PRODUCT_SERVICE_URL="http://localhost:3002/"
VUE_APP_ORDER_SERVICE_URL="http://localhost:3000/"
```

3. Install dependencies and start frontend:

```bash
npm install
npm run serve
```

4. Open:

```text
http://localhost:8080/
```

## Run In Containers

This mode runs backend services and the frontend as Docker containers.

1. Start backend services:

```bash
docker compose up -d
```

2. Build frontend image:

```bash
docker build -t store-front-bb:latest .
```

3. Find the backend Docker network name:

```bash
docker network ls
```

Look for a network ending with `_backend_services` (for example: `store-front-bb_backend_services`).

4. Run frontend container on that network:

```bash
docker run --rm -p 8080:8080 --name store-front-bb --network <your_backend_services_network> store-front-bb:latest
```

5. Open:

```text
http://localhost:8080/
```

## Stop Services

- Stop local dev frontend: `Ctrl + C`
- Stop backend containers:

```bash
docker compose down
```

- Stop frontend container (if running):

```bash
docker stop store-front-bb
```