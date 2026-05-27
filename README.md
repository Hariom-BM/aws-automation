# Hosting Control Panel

A simple admin control panel for onboarding a new client and triggering a simulated deployment workflow.

## Tech stack

- **Frontend:** React (Create React App), Fetch API, `setInterval` polling
- **Backend:** Node.js, Express, in-memory storage
- **No authentication, Docker, or AWS** — deployment steps are simulated with `setTimeout`

## Project structure

```
deployment-assignment/
├── server/server.js              # Express API
└── client/client/                # React app
    └── src/App.js                # Onboarding form + status polling
```

## Quick start

### 1. Backend

From this folder (workspace root):

```bash
npm install
npm start
```

Server runs at **http://localhost:5000**

### 2. Frontend

In a second terminal:

```bash
cd deployment-assignment/client/client
npm install
npm start
```

App runs at **http://localhost:3000**

## Usage

1. Open the React app in your browser.
2. Enter **Client Name**, **Domain**, and **Docker Image**.
3. Click **Deploy**.
4. The UI shows the deployment ID and live status (`Pending` → `Completed` or `Failed`).
5. Status updates automatically every 2 seconds until the deployment finishes.

To simulate a **Failed** deployment, include `fail` or `error` in any form field (for example, `myapp:fail` as the image).

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/deploy` | Create deployment, return ID immediately |
| `GET` | `/api/status/:id` | Return current deployment status |

See [deployment-assignment/README.md](deployment-assignment/README.md) for request/response examples and architecture details.
