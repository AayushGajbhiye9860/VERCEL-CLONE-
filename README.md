# Vercel Clone

A self-hosted deployment platform that replicates core Vercel functionality. Accepts a GitHub repository URL, clones and builds the project inside an isolated Docker container, uploads the build output to Amazon S3, and serves it through a custom reverse proxy — giving each deployment its own subdomain.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [AWS Infrastructure Setup](#aws-infrastructure-setup)
- [Local Setup](#local-setup)
- [Environment Variables](#environment-variables)
- [Running the Services](#running-the-services)
- [API Reference](#api-reference)
- [Service Ports](#service-ports)
- [How It Works](#how-it-works)
- [Learn More](#learn-more)

---

## Architecture Overview

```
User / Client
     |
     v
[ Frontend (Next.js) ]
     |
     v  POST /project
[ API Server :9000 ]  ──────────────────> [ AWS ECS / Fargate ]
     |                                          |
     | (queues task)                     [ Build Server (Docker) ]
     |                                          |
     v                                    git clone + npm build
[ Socket.IO Server :9002 ] <─── logs ─── upload dist/ to S3
     |
     v  (real-time log streaming)
  Browser

User visits: <slug>.yourdomain.com
     |
     v
[ S3 Reverse Proxy :8000 ]
     |
     v
  Serves static files from S3 bucket
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API Server | Node.js, Express, TypeScript |
| Build Server | Node.js, Docker, Shell |
| Frontend | Next.js, React, TypeScript |
| Reverse Proxy | Node.js, http-proxy |
| Real-time Logs | Socket.IO |
| Object Storage | Amazon S3 |
| Container Orchestration | AWS ECS with Fargate |
| Container Registry | AWS ECR |
| Queue / Pub-Sub | Redis |

---

## Project Structure

```
vercel-clone/
├── api-server/          # REST API — accepts deploy requests, triggers ECS tasks
├── build-server/        # Dockerized build worker — clones, builds, uploads to S3
├── s3-reverse-proxy/    # Subdomain-based reverse proxy to S3 static assets
├── frontend-nextjs/     # Web UI for submitting GitHub URLs and viewing logs
└── static/              # Static assets
```

---

## Prerequisites

Before running this project, ensure the following are installed and configured:

- **Node.js** v18 or higher
- **Docker** (for building and pushing the build server image)
- **AWS CLI** configured with appropriate IAM permissions
- **Redis** (local or remote instance)
- An **AWS account** with the following services available:
  - S3
  - ECS (with a configured cluster and task definition)
  - ECR
  - Fargate-compatible VPC, subnets, and security groups

---

## AWS Infrastructure Setup

### 1. Create an S3 Bucket

Create a bucket to store build artifacts. Enable public read access or configure a bucket policy depending on how assets will be served.

### 2. Create an ECR Repository

```bash
aws ecr create-repository --repository-name vercel-clone-build-server
```

### 3. Build and Push the Docker Image

```bash
cd build-server
docker build -t vercel-clone-build-server .
docker tag vercel-clone-build-server:latest <your-ecr-uri>:latest
docker push <your-ecr-uri>:latest
```

### 4. Create an ECS Cluster and Task Definition

- Create an ECS cluster with Fargate as the launch type.
- Register a task definition that uses the ECR image above.
- Note down the **cluster ARN** and **task definition ARN** — these are required by the API server.

---

## Local Setup

Clone the repository and install dependencies for each service:

```bash
git clone https://github.com/AayushGajbhiye9860/VERCEL-CLONE-.git
cd VERCEL-CLONE-

cd api-server && npm install
cd ../build-server && npm install
cd ../s3-reverse-proxy && npm install
cd ../frontend-nextjs && npm install
```

---

## Environment Variables

### api-server/.env

```env
PORT=9000
REDIS_URL=redis://localhost:6379
AWS_REGION=your-aws-region
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
CLUSTER_ARN=arn:aws:ecs:<region>:<account-id>:cluster/<cluster-name>
TASK_ARN=arn:aws:ecs:<region>:<account-id>:task-definition/<task-name>:<revision>
SUBNET_ID_1=subnet-xxxxxxxx
SUBNET_ID_2=subnet-yyyyyyyy
SUBNET_ID_3=subnet-zzzzzzzz
SECURITY_GROUP_ID=sg-xxxxxxxx
```

### s3-reverse-proxy/.env

```env
PORT=8000
AWS_REGION=your-aws-region
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET=your-s3-bucket-name
BASE_DOMAIN=yourdomain.com
```

---

## Running the Services

Start the API server:

```bash
cd api-server
node index.js
```

Start the reverse proxy:

```bash
cd s3-reverse-proxy
node index.js
```

The build server does not run locally — it runs as a Docker container inside AWS ECS, triggered by the API server when a deployment is requested.

To start the frontend:

```bash
cd frontend-nextjs
npm run dev
```

---

## API Reference

### Deploy a Project

**POST** `/project`

Request body:

```json
{
  "gitURL": "https://github.com/username/repo.git",
  "slug": "my-project"
}
```

Response:

```json
{
  "status": "queued",
  "data": {
    "projectSlug": "my-project",
    "url": "http://my-project.yourdomain.com"
  }
}
```

If `slug` is omitted, the server generates one automatically.

---

## Service Ports

| Service | Port |
|---|---|
| API Server | 9000 |
| Socket.IO Log Server | 9002 |
| S3 Reverse Proxy | 8000 |
| Frontend (dev) | 3000 |

---

## How It Works

1. **Submit**: The user provides a public GitHub repository URL via the frontend or API.
2. **Queue**: The API server registers a deployment task and launches a new ECS Fargate task using the build server Docker image.
3. **Build**: The build server container clones the repository, runs the build command (`npm run build` or equivalent), and streams logs back via Redis pub/sub.
4. **Upload**: Compiled output from the `dist/` or `build/` directory is uploaded to S3 under a path keyed by the project slug.
5. **Serve**: Any request to `<slug>.yourdomain.com` hits the reverse proxy, which maps the subdomain to the corresponding S3 path and streams the static files back to the client.
6. **Logs**: Real-time build logs are broadcast from the build container through Redis to the Socket.IO server, and then streamed to the browser.

---

## Learn More

This project was built following the architecture described in:

- YouTube walkthrough: https://youtu.be/0A_JpLYG7hM
- Architecture diagram: https://app.eraser.io/workspace/0f8XnDF61iGcatypPqIR

Supporting learning resources:

- Node.js fundamentals: https://youtube.com/playlist?list=PLinedj3B30sDby4Al-i13hQJGQoRQDfPo
- Redis crash course: https://youtu.be/Vx2zPMPvmug
- Docker (Part 1): https://youtu.be/31k6AtW-b3Y
- Docker (Part 2): https://youtu.be/xPT8mXa-sJg
- Docker with AWS ECS and ECR: https://youtu.be/AiiFbsAlLaI

---

## License

This project is intended for educational purposes. Refer to the repository for licensing details.
