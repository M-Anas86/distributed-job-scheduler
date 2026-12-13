# Distributed Job Scheduler

A distributed job scheduling system built with **Java, Spring Boot, MySQL, React, and Vite**. It allows users to manage background jobs, execute tasks through worker instances, monitor execution status, and handle failed jobs through a Dead Letter Queue (DLQ).

## Overview

The Distributed Job Scheduler is designed to manage asynchronous background tasks using a backend scheduler and multiple worker instances.

It provides a dashboard to monitor jobs and workers, track execution progress, and inspect failed tasks.

## Features

- **Job Management:** Create, view, and monitor scheduled jobs.
- **Worker Management:** Manage multiple worker instances for background execution.
- **Job Execution:** Execute jobs using a worker pool with concurrency control.
- **Retry Mechanism:** Retry failed jobs based on the configured retry policy.
- **Dead Letter Queue:** Keep track of jobs that fail after retry attempts.
- **Worker Heartbeats:** Monitor worker activity through periodic heartbeat signals.
- **Execution Monitoring:** Track job states such as Pending, Running, Completed, Failed, and Dead.
- **Dashboard:** View job and worker information through a React-based interface.

## Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring Data JPA
- Maven
- MySQL
- REST APIs

### Frontend
- React
- Vite
- Tailwind CSS
- JavaScript

### Deployment
- Render – Backend hosting
- Vercel – Frontend hosting
- Aiven – MySQL database hosting

## Architecture

The application follows a frontend-backend architecture with worker-based background job execution.

```text
              React Frontend
                    |
                    v
             Spring Boot API
                    |
                    v
                MySQL DB
                    |
                    v
             Job Scheduling
                    |
             +------+------+
             |             |
          Worker 1      Worker 2
             |             |
             +------+------+
                    |
             Job Execution
                    |
          +---------+---------+
          |                   |
       Success              Failure
          |                   |
      Completed          Retry Mechanism
                              |
                         Dead Letter Queue
```

## Job Lifecycle

Jobs move through different execution states:

1. **PENDING** – Job is waiting for execution.
2. **RUNNING** – A worker is processing the job.
3. **COMPLETED** – Job execution finished successfully.
4. **FAILED** – Job execution failed.
5. **DEAD** – Job exhausted its configured retries and moved to the Dead Letter Queue.

## Running Locally

### Prerequisites

- Java 21
- Maven
- Node.js and npm
- MySQL

### Backend Setup

1. Clone the repository:

```bash
git clone https://github.com/M-Anas86/distributed-job-scheduler.git
```

2. Navigate to the backend project directory.

3. Configure your MySQL database connection in the Spring Boot application configuration.

4. Start the backend:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

### Frontend Setup

1. Navigate to the frontend project directory.
2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file and configure the backend URL:

```env
VITE_API_URL=http://localhost:8080
```

Replace the port if your backend uses a different local port.

4. Start the frontend:

```bash
npm run dev
```

## Deployment

The backend is deployed on Render, and the frontend is deployed on Vercel.

**Backend API:**  
https://distributed-job-schedulers.onrender.com

The frontend communicates with the backend using the `VITE_API_URL` environment variable.

## Future Improvements

- Dynamic worker scaling.
- Improved job distribution and load balancing.
- Advanced scheduling strategies.
- Distributed tracing and monitoring.
- Enhanced failure recovery mechanisms.

## Author

**Mohammad Anas**

- GitHub: [M-Anas86](https://github.com/M-Anas86)

---

*Built as a project to explore distributed job execution, worker coordination, concurrency management, and reliable background processing.*
