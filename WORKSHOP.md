# Docker and Compose Student Workshop

## Lab Goal

Containerize a three-tier chatbot application from its source code. You will write both Dockerfiles, the Nginx configuration, the Docker Compose file, and a GitHub Actions workflow yourself, then build, run, inspect, and deploy the system on a self-hosted runner.

Maximum class time: 90 minutes. Students register and start their own self-hosted runner during the lab. To fit the limit, each student/team must already have a dedicated Linux VM with Docker Engine and the Compose plugin installed, plus access to a GitHub repository they administer. Optional exploration and challenges are for after the timed lab.

## Requirements

- Docker Engine installed and running
- Docker Compose plugin (`docker compose` command)
- A terminal and a web browser
- Host port 8080 available
- A GitHub repository where you can push to the `main` branch
- A dedicated Linux VM/host with Docker Engine and the Compose plugin installed; students will register it as a GitHub self-hosted runner
- Admin access to the GitHub repository to add a runner and repository secrets

## Starter Files

The starter contains the application code and package manifest, but intentionally omits these files for you to create:

- `backend/Dockerfile`
- `frontend/Dockerfile`
- `frontend/nginx.conf`
- `docker-compose.yml`
- `.github/workflows/deploy.yml`

Do not look for completed versions in the starter archive. Use the requirements and checkpoints below to design your own files.

## Application Map

```text
Browser --HTTP :8080--> frontend (Nginx, container port 80)
                              | static HTML/CSS/JS
                              `-- /api/* and /health --> backend:3000
                                                            |
                                                            `--> database:3306
```

The browser should connect only to Nginx. Nginx serves the static frontend and proxies API requests to the backend. The backend connects to MySQL. The `backend` and `database` names should be usable for internal service discovery; neither the backend nor the database needs a host-published port.

## 1. Prepare the Environment

**Timebox: 8 minutes**

Copy the supplied environment template:

```sh
cp .env.example .env
```

Change the example passwords in `.env`. Keep `MYSQL_USER` and `DB_USER` identical, and keep `MYSQL_PASSWORD` and `DB_PASSWORD` identical. Do not commit or share `.env`.

Read `backend/package.json` and `backend/server.js`. Identify the backend start command, container port, health endpoint, and database environment variables. Inspect `frontend/index.html` and `frontend/app.js` to see which routes the browser calls.

## 2. Write the Backend Dockerfile

**Timebox: 8 minutes**

Create `backend/Dockerfile`. It must:

- Use a Node.js 18 Alpine base image.
- Set an application working directory.
- Copy the package manifest and install the dependencies.
- Copy the backend source into the image.
- Document port 3000 with `EXPOSE`.
- Start the app using the existing `npm start` script.

Build checkpoint (after writing the Compose file in section 4):

```sh
docker compose build backend
```

Think about why copying package files before application source can improve build caching.

## 3. Write the Frontend Dockerfile and Nginx Configuration

**Timebox: 10 minutes**

Create `frontend/Dockerfile` using an Nginx Alpine base image. It must install your custom Nginx configuration and copy `index.html`, `style.css`, and `app.js` to Nginx's static document directory. Document container port 80 and keep Nginx running in the foreground.

Create `frontend/nginx.conf` with one server listening on port 80. Configure it to:

- Serve the frontend files from Nginx's document root, with `index.html` as the index.
- Serve static requests, using a fallback to `index.html` where appropriate.
- Proxy `/api/` requests to the Compose service named `backend` on port 3000.
- Proxy `/health` requests to the backend on port 3000.
- Forward the original `Host` header on proxied requests.

Do not proxy to `localhost`: inside the frontend container, `localhost` refers to that same frontend container. Use the backend's Compose service name for container-to-container traffic.

## 4. Write the Compose File

**Timebox: 15 minutes**

Create `docker-compose.yml` with three services:

- **database:** use MySQL 8.0; provide the database name, user, and passwords from `.env`; do not publish port 3306 to the host.
- **backend:** build from `./backend`; provide `DB_HOST=database` plus the database credentials; wait for the database health check before starting.
- **frontend:** build from `./frontend`; publish host port 8080 to container port 80; start after the backend.

Attach the services to a user-defined bridge network. Use Compose service names for internal connections. Add a database health check so the backend waits for MySQL to be ready. Add a backend health check using its `/health` endpoint. Do not hard-code passwords in the Compose file.

Optional extension: declare a named volume for MySQL data and mount it at MySQL's data directory. Explain the difference between an image's anonymous volume and a named Compose volume.

## 5. Validate and Run

**Timebox: 8 minutes**

After creating all four files, validate the Compose model and launch the stack:

```sh
docker compose config
docker compose up --build -d
docker compose ps
```

Wait until the database is healthy. Open <http://localhost:8080>, send a few messages, then use **Load History** and **Stats**.

Check the API through Nginx:

```sh
curl http://localhost:8080/health
```

The response should include `"status":"ok"`. The browser should use the frontend on port 8080; it should not need direct access to the backend or database ports.

## 6. Register Your Self-Hosted Runner

**Timebox: 15 minutes**

In your repository, open **Settings > Actions > Runners > New self-hosted runner**. Choose Linux and the VM's architecture, then follow the commands GitHub displays on your VM. The page provides a short-lived registration token; use it only in the VM terminal and never commit or share it.

During runner configuration, add the label `docker-deploy`. Install and start the runner as a service using the commands shown by GitHub or its runner guide. Confirm that the runner appears **Online** in repository settings. On the VM, verify Docker access as the account that runs the GitHub runner:

```sh
docker info
docker compose version
```

If the runner service account needs Docker group access, an administrator must grant it and restart the runner service. Docker group membership is effectively root access. Use only a dedicated, isolated VM, never a shared personal workstation or sensitive production host. Keep the runner online for the workflow exercise.

In the repository's **Settings > Secrets and variables > Actions**, add repository secrets for `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD`. Use strong lab-only values. The workflow should provide the matching database/user names and database host from the workshop configuration, and create `.env` during the job from the secrets. Never commit `.env`, print the secrets, or upload `.env` as an artifact.

## 7. Add GitHub Actions CI/CD

**Timebox: 18 minutes**

Create `.github/workflows/deploy.yml`. The workflow must run on the self-hosted runner and deploy the application to that same runner host.

### Workflow requirements

Configure the workflow to:

- Trigger on pushes to `main` and support a manual `workflow_dispatch` run.
- Run on the self-hosted runner label you configured.
- Set `permissions` to the minimum needed to read the repository contents.
- Set a finite job timeout (for example, `timeout-minutes: 15`).
- Check out the code, create a restricted-permission `.env` from GitHub Actions secrets, validate the Compose configuration, and build the images.
- Deploy on the runner with Compose, then check `http://localhost:8080/health` and fail if the response is not healthy.
- Avoid running deployment workflows for pull requests from forks or other untrusted code on this self-hosted runner. Only trusted maintainers should be able to change and trigger this workflow.

Use the Actions log to confirm which runner picked up the job. A successful workflow must leave the app running on the runner host and pass the health check. A GitHub-hosted runner would not meet this lab's deployment goal because its machine is temporary and is not the target host.

## 8. Confirm the Deployment

**Timebox: 8 minutes**

After the workflow succeeds, open <http://localhost:8080> on the runner host, or use the runner host's address and port from a machine that can reach it. Send a message and check that the deployed app responds.

In the Actions run, identify the checkout, Compose validation/build, deployment, and smoke-test steps. Confirm that the workflow failed if the health endpoint was unavailable. Do not expose port 8080 to the public internet for this exercise; use a trusted lab network or access it locally on the runner.

## Completion Checklist

- Both services build from student-authored Dockerfiles.
- Nginx serves the chat UI and proxies `/api/` and `/health` to the backend.
- Compose starts the three services on a private network.
- The frontend is reachable at <http://localhost:8080>.
- A chat message is stored and appears in history.
- GitHub Actions runs on the configured self-hosted runner and deploys the stack there.
- The workflow's health check passes, and the workflow uses GitHub Actions secrets rather than committed passwords.
- You can explain `EXPOSE` versus Compose `ports`, and a container port versus a host port.
- You can explain why services use Compose DNS names instead of `localhost` to reach one another.

## After the 90-Minute Lab: Explore the Running Stack

The following investigation prompts, persistence experiment, and challenge tasks are optional follow-up work; they are not part of the 90-minute class limit. Keep the services running and record what you observe.

### Troubleshoot the stack

```sh
docker compose logs --tail=50 database backend frontend
docker network ls
docker compose ps
```

- For each connection, identify the caller, destination service name, and container port.
- Check that the Nginx upstream matches the backend service name, and that the backend database host matches the database service name.
- If the backend cannot connect to MySQL, compare credential values and inspect database health. After changing a Dockerfile or copied source file, rebuild with `docker compose up --build -d`.

### Investigate persistence

- Send a message and confirm it is visible in chat history.
- Recreate the database container and check whether the message remains.
- Add a named volume and repeat the test to confirm data survives container replacement.
- Explain how the named volume changes the lifetime of the database files. Do not run `docker compose down -v` until you are ready to delete the lab data.

### Trace a request

- Open browser developer tools, send a chat message, and inspect the request URL, method, status, and response body.
- Explain which component receives the browser request first, which routes it onward, and which component writes the message to storage.
- Compare the browser request with the service logs:

```sh
docker compose logs --since=5m frontend backend database
```

### Inspect containers and images

```sh
docker compose ps
docker compose top
docker image ls
docker image history <image-name>
```

- Which command shows the processes inside each service container?
- Which image layers correspond to the base image, dependency installation, and application files?
- What is the difference between an image and a running container?
- What changes when you rebuild after editing only a source file? Which build steps can be reused?

### Explore networking and published ports

```sh
docker network ls
docker network inspect <compose-network-name>
docker compose port frontend 80
```

- Which containers are attached to the Compose network?
- Why can Nginx reach `backend:3000` while a browser on the host cannot use the name `backend`?
- Which ports are published to the host? Confirm that the database port is not published.
- What fails if the Nginx upstream uses `localhost:3000` instead of the backend service name?

### Examine Nginx and HTTP behavior

```sh
curl -i http://localhost:8080/
curl -i http://localhost:8080/health
curl -I http://localhost:8080/style.css
```

- Compare the headers for the HTML page, health endpoint, and CSS file.
- Which responses come from Nginx itself, and which are proxied from the backend?
- What changes in the response if you temporarily break the upstream service name, then restore it?

### Observe health and resource use

```sh
docker compose ps
docker stats
```

- What happens to the reported health state if a health check fails?
- Does `depends_on` mean a dependency is healthy, or only that it was started? How does your configuration express readiness?
- Which service uses the most memory while idle? Does that change while sending requests?

### Verify persistence

- Send a message and confirm it is visible in chat history.
- Recreate only the database container and check whether the message remains.
- Explain how the named volume changes the lifetime of the database files.
- Do not run `docker compose down -v` until you are ready to delete the lab data.

## Challenge Tasks

1. Change the host-side frontend port and verify the app still works.
2. Add a backend route and expose it through Nginx.
3. Add a named MySQL volume and prove data survives container replacement.
4. Inspect image sizes with `docker image ls` and explain what each image contains.
5. Add static-asset cache headers in Nginx and inspect a response with `curl -I`.

## Cleanup

```sh
docker compose down
```

To also delete database volumes after the lab:

```sh
docker compose down -v
```