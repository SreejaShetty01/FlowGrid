# FlowGrid

> A self-hostable visual workflow automation platform for building, executing and monitoring automated workflows.

FlowGrid helps users connect applications, configure workflow logic, and automate repetitive tasks through a visual workflow builder. It combines integrations, triggers, AI-powered actions and background execution in one platform.

## 🚀 Overview

Modern applications often require repetitive tasks to be performed across multiple services. Managing these tasks manually can be time-consuming and difficult to maintain.

FlowGrid provides a visual environment where users can create workflows by connecting nodes, configuring actions, and defining execution conditions.

The platform is designed with a modular architecture that separates the web application, background workers, real-time communication, and data storage.

---

## 📌 Problem

- Repetitive tasks require unnecessary manual effort.
- Managing workflows across multiple applications can become complex.
- Integrating different services often requires custom code.
- Monitoring workflow execution and failures can be difficult.
- Scaling automation requires reliable background processing.

## 💡 Solution

FlowGrid provides a centralized workflow automation platform that allows users to:

- Design workflows using a visual node-based interface.
- Connect supported applications and services.
- Configure triggers, actions, and logical conditions.
- Execute workflows through background workers.
- Monitor workflow execution and results.
- Store workflow configurations and execution records persistently.

---

## ✨ Features

### 1. Visual Workflow Builder

Create workflows using a node-based visual interface.

- Add and connect workflow nodes.
- Configure individual node properties.
- Organize workflow execution steps.
- Validate workflow connections.

### 2. Application Integrations

Connect supported external services through configurable integration nodes.

Current integrations include:

- GitHub
- Slack
- Discord
- Notion
- HTTP requests

### 3. AI Integrations

Build workflows that use AI providers.

Supported integrations include:

- OpenAI
- Google Gemini
- Anthropic

### 4. Workflow Triggers

Start workflows using different trigger mechanisms.

- Manual execution
- Scheduled execution using cron triggers
- Webhook-based triggers

### 5. Workflow Logic

Control how workflows execute using logic nodes.

- Conditions
- Filters
- Delays
- Data transformations
- Logging

### 6. Background Execution

FlowGrid uses a background processing architecture to execute workflows asynchronously.

- Queue-based job processing
- Worker-based execution
- Scheduled workflow execution
- Execution status tracking

### 7. Real-Time Updates

A dedicated WebSocket service supports real-time execution updates and communication between the application and clients.

### 8. Workflow Templates

Use predefined workflow templates to get started with common automation scenarios.

### 9. Credential Management

Manage integration credentials used by workflows, with sensitive credential data handled through the application's security utilities.

---

## 🏗️ Architecture

FlowGrid follows a modular, multi-service architecture.

```text
                       ┌─────────────────────┐
                       │        USER         │
                       └──────────┬──────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │     Next.js Web     │
                       │   Visual Workflow   │
                       │       Builder       │
                       └──────────┬──────────┘
                                  │
                                  ▼
                       ┌─────────────────────┐
                       │    tRPC / API       │
                       │   Application      │
                       │      Server         │
                       └──────────┬──────────┘
                                  │
                       ┌──────────┴──────────┐
                       │                     │
                       ▼                     ▼
              ┌────────────────┐    ┌────────────────┐
              │   PostgreSQL   │    │     Redis      │
              │   + Prisma     │    │  Queue / PubSub│
              └────────────────┘    └───────┬────────┘
                                            │
                                            ▼
                                   ┌────────────────┐
                                   │  BullMQ Worker │
                                   │ Workflow Engine│
                                   └───────┬────────┘
                                           │
                                           ▼
                                   ┌────────────────┐
                                   │ External APIs  │
                                   │ AI / Services  │
                                   └────────────────┘

                       ┌─────────────────────┐
                       │   Realtime Service  │
                       │      WebSocket      │
                       └─────────────────────┘
```

### Main Components

| Component | Responsibility |
|---|---|
| Web Application | User interface and workflow builder |
| tRPC API | Application API communication |
| Worker | Background workflow execution |
| Redis | Job queue and messaging |
| PostgreSQL | Persistent application data |
| Prisma | Database access and schema management |
| Realtime Service | WebSocket-based communication |

---

## 🗄️ Database

FlowGrid uses PostgreSQL as its relational database and Prisma ORM for database access.

The database manages application information such as:

- User accounts and sessions
- Workflow configurations
- Workflow executions
- Individual node execution records
- Integration credentials
- Trigger and action records
- Usage records

### Database Models

The Prisma schema includes models such as:

- `User`
- `Workflow`
- `WorkflowRun`
- `NodeRun`
- `Credentials`
- `Trigger`
- `Action`
- `AvailableAction`
- `AvailableTrigger`
- `UsageRecord`

These models support workflow management, execution tracking, authentication, and integration configuration.

---

## 🔄 How Workflow Execution Works

A typical workflow execution follows this process:

```text
1. User creates a workflow
             ↓
2. User configures nodes and connections
             ↓
3. Workflow is saved
             ↓
4. Workflow execution is triggered
             ↓
5. Execution job enters the queue
             ↓
6. Background worker processes the job
             ↓
7. Configured nodes execute
             ↓
8. Execution results are recorded
             ↓
9. Status updates are communicated
```

Redis and BullMQ support background job processing, while PostgreSQL stores persistent application records.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Web application framework |
| React 19 | User interface |
| TypeScript | Application development |
| Tailwind CSS | Styling |
| React Flow | Visual workflow editor |
| tRPC | Type-safe API communication |
| PostgreSQL | Relational database |
| Prisma ORM | Database management |
| Redis | Queue and messaging |
| BullMQ | Background job processing |
| WebSockets | Real-time communication |
| Better Auth | Authentication |
| Turborepo | Monorepo management |
| pnpm | Package management |
| Docker | Containerization |

---

## 📂 Project Structure

```text
FlowGrid/
│
├── apps/
│   ├── web/
│   │   ├── app/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── server/
│   │
│   ├── worker/
│   │   └── src/
│   │       ├── engine/
│   │       ├── executors/
│   │       └── worker.ts
│   │
│   └── realtime/
│       └── src/
│
├── packages/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── src/
│   │
│   ├── shared/
│   │   └── src/
│   │
│   ├── eslint-config/
│   └── typescript-config/
│
├── docker-compose.yml
├── Dockerfile
├── pnpm-workspace.yaml
├── package.json
├── pnpm-lock.yaml
├── turbo.json
└── README.md
```

---

## 💻 Getting Started

### Prerequisites

Make sure you have installed:

- Git
- Docker Desktop
- Docker Compose

### Clone the Repository

```bash
git clone https://github.com/SreejaShetty01/FlowGrid.git
```

Move into the project directory:

```bash
cd FlowGrid
```

### Environment Configuration

Create your local environment file from the example:

```bash
cp .env.docker.example .env.docker
```

On Windows PowerShell, you can also use:

```powershell
Copy-Item .env.docker.example .env.docker
```

Open `.env.docker` and configure the required values.

Replace the placeholder values for:

- `BETTER_AUTH_SECRET`
- `ENCRYPTION_KEY`

Use secure, randomly generated values. Keep this file private.

### Run with Docker

Build and start the services:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

### Access the Application

Once the services are running:

| Service | URL |
|---|---|
| FlowGrid Web Application | http://localhost:3001 |
| Realtime Health Check | http://localhost:3101/health |

The database and Redis services are also started through Docker Compose.

### Stop the Application

```bash
docker compose down
```

To stop the application and remove its containers while retaining named database volumes:

```bash
docker compose down
```

---

## 🐳 Docker Services

The Docker Compose configuration manages the following services:

| Service | Purpose |
|---|---|
| Web | Next.js application |
| Worker | Background workflow execution |
| Realtime | WebSocket communication |
| Bootstrap | Database setup and initialization |
| PostgreSQL | Persistent relational storage |
| Redis | Queue and messaging infrastructure |

---

## 🔐 Security

FlowGrid includes security-related utilities and practices:

- Environment variables for sensitive configuration.
- Encrypted credential handling.
- Authentication and session management.
- Webhook security utilities.
- Server-side handling of sensitive operations.

**Important:** Never commit `.env.docker`, API keys, database passwords, or other secrets to GitHub.

---

## 📚 What I Learned

Working on FlowGrid provides an opportunity to explore:

- Building full-stack applications using Next.js and React.
- Designing visual workflow editors.
- Working with monorepo architecture.
- Implementing background job processing.
- Understanding Redis and BullMQ.
- Designing relational databases using PostgreSQL.
- Using Prisma ORM.
- Working with WebSocket communication.
- Integrating external APIs and AI providers.
- Containerizing multi-service applications with Docker.

---

## 🔮 Future Improvements

Potential improvements include:

- Adding more third-party integrations.
- Expanding the workflow template library.
- Improving workflow debugging and error reporting.
- Adding advanced execution analytics.
- Supporting more trigger and scheduling options.
- Improving workflow versioning and collaboration.
- Enhancing monitoring and observability.

---

## 🔗 Links

### GitHub Repository

[FlowGrid – GitHub](https://github.com/SreejaShetty01/FlowGrid)

---

---

⭐ If you find this project interesting, feel free to explore the repository.
