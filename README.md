# MediTrack: Three-Tier App on Kubernetes with CI/CD

A patient dashboard (React, Node.js, MongoDB Atlas) packaged with Docker, built and deployed automatically by GitHub Actions, and run on Kubernetes with Helm.

The application is simple on purpose. The focus of this project is the **DevOps workflow around it**: containers, a CI/CD pipeline, Kubernetes and Helm.

<!-- Add a screenshot of the running dashboard here -->
![MediTrack dashboard](Docs/dashboard.png)

## Tech stack

| Layer         | Tools                                             |
|---------------|---------------------------------------------------|
| Frontend      | React (Vite), Tailwind CSS, served by nginx       |
| Backend       | Node.js, Express, Mongoose                        |
| Database      | MongoDB Atlas                                     |
| Containers    | Docker (multi-stage builds), Docker Compose       |
| CI/CD         | GitHub Actions, Docker Hub, self-hosted runner    |
| Orchestration | Kubernetes (kind), nginx Ingress, Helm            |

## Repository structure

```
.
├── backend/                 # Express API, Dockerfile, seed data
├── frontend/                # React (Vite) app, Dockerfile
├── helm/meditrack/          # Helm chart (Deployments, Services, Ingress)
├── k8s/kind-config.yaml     # kind cluster: control-plane + worker node
├── docker-compose.yml       # Run both tiers locally with Docker
└── .github/workflows/       # CI/CD pipeline
```

## Architecture

**Traffic Flow:**
1. Users access the application through the browser.
2. The Ingress Controller receives incoming HTTP traffic on port `80`.
3. Requests to `/` are forwarded to the Frontend Service.
4. Requests to `/api` are forwarded to the Backend Service.
5. The Backend Service communicates with MongoDB Atlas to perform database operations.


## Containerization

Each tier has its own Dockerfile and .dockerignore (both exclude node_modules and .env). Docker Compose ties them together.

**Backend: backend/Dockerfile**
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 5000
CMD ["node", "server.js"]
```

The database URL is not baked into the image. It is passed at run time:
```bash
docker build -t meditrack-backend ./backend
docker run -p 5000:5000 --env-file backend/.env meditrack-backend
```

**Frontend: frontend/Dockerfile (multi-stage)**
```dockerfile
# Stage 1: build the React app
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

# Stage 2: serve the static files with nginx
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

Stage 1 uses Node to build the app. 
Stage 2 copies only the dist output into a small nginx image, with no Node, source code or node_modules.
Vite reads VITE_API_URL at build time, so it is passed as a build argument:

```bash
docker build --build-arg VITE_API_URL=http://localhost:5000 -t meditrack-frontend ./frontend
docker run -p 8000:80 meditrack-frontend
```

## Run it locally

### Option 1: Node.js (no Docker)

```bash
# Backend
cd backend
npm install
# create backend/.env with: MONGO_URI=mongodb+srv://<user>:<password>@<cluster>/meditrack
node seed.js      # loads sample patient data into MongoDB
node server.js    # API on http://localhost:5000

# Frontend (new terminal)
cd frontend
# create frontend/.env with: VITE_API_URL=http://localhost:5000
npm install
npm run dev
```

### Option 2: Docker Compose

![Docker Hub](Docs/dockerhub-images.png)

```bash
docker compose up --build
```

Open `http://localhost:8000`. The backend reads `MONGO_URI` from `backend/.env`.

### Option 3: Kubernetes (kind and Helm)

Prerequisites: Docker, [kind](https://kind.sigs.k8s.io/), kubectl and Helm.

```bash
# 1. Create the cluster (control-plane + worker, ports 80/443 mapped to the worker)
kind create cluster --name meditrack --config k8s/kind-config.yaml

# 2. Install the ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=120s

# 3. Create the secret (kept out of Git on purpose)
kubectl create secret generic backend-secret \
  --from-literal=MONGO_URI="<your-mongodb-atlas-uri>"

# 4. Deploy the app with Helm
helm upgrade --install meditrack helm/meditrack
```

Open `http://localhost`.

## CI/CD Pipeline

The project implements an automated CI/CD pipeline using **GitHub Actions, Docker Hub, Helm, and a self-hosted GitHub Actions runner**.

![CI-CD Pipeline](Docs/cicd-pipeline.png)

Add these repository secrets in **Settings > Secrets and variables > Actions**:

| Secret                | Value                                             |
|-----------------------|---------------------------------------------------|
| `DOCKERHUB_USERNAME`  | Docker Hub username                               |
| `DOCKERHUB_TOKEN`     | Docker Hub access token with Read & Write access  |

### Pipeline Workflow

1. **Trigger:** The pipeline automatically starts whenever new code is pushed to the `main` branch.

2. **Build and Push:** GitHub Actions uses a GitHub-hosted runner to build the frontend and backend Docker images and push them to Docker Hub with two tags:
   - `latest` – identifies the latest image.
   - `commit SHA` – uniquely identifies the image associated with a particular Git commit.

3. **Deployment:** After the build-and-push job succeeds, the deploy job runs on a self-hosted GitHub Actions runner installed on the local machine.

4. **Helm Deployment:** The self-hosted runner executes `helm upgrade --install`, passing the commit SHA as the image tag to deploy the corresponding frontend and backend images to the Kind cluster.

5. **Rollout Verification:** The pipeline waits for the Kubernetes deployments to complete their rollout, ensuring the updated application is successfully deployed.

### Why a Self-Hosted Runner?

The Kubernetes cluster is running locally using **Kind**, which is not directly accessible from GitHub-hosted runners.

A self-hosted runner bridges this gap by executing deployment commands on the local machine, where the Kind cluster and its Kubernetes configuration are accessible.

**Cloud Deployment Alternative:** If the application were deployed to a managed Kubernetes service such as Amazon EKS, Google GKE, or Azure AKS, the deployment job could run on a GitHub-hosted runner using securely configured Kubernetes credentials stored in GitHub Secrets.

The deploy job needs a self-hosted runner on a machine that has `kubectl`, `helm` and access to the cluster.

## Helm Integration

Helm was introduced to simplify Kubernetes application deployment and manage the application's Kubernetes resources through a reusable Helm chart.

![Kubernetes](Docs/kubernetes-resources.png)
![Helm](Docs/helm-release.png)

### How Helm Was Integrated

1. **Helm Installation:** Installed Helm CLI on the local Windows machine and configured its PATH environment variable.

2. **Chart Creation:** Created a Helm chart for MediTrack inside `helm/meditrack/` to organize the application's Kubernetes configurations.

3. **Configuration Management:** Used `values.yaml` to manage configurable deployment settings, including container image repositories, image tags, replica counts, and service configurations.

4. **Kubernetes Templates:** Organized Kubernetes resources such as Deployments, Services, and Ingress into reusable Helm templates.

5. **Initial Deployment:** Installed the application on the Kind cluster using:

   ```bash
   helm install meditrack helm/meditrack
   ```

6. **Automated Deployment:** Integrated Helm into the GitHub Actions CD workflow using:

   ```bash
   helm upgrade --install meditrack helm/meditrack \
     --set frontend.image.tag=$IMAGE_TAG \
     --set backend.image.tag=$IMAGE_TAG
   ```

   The commit SHA is passed as the image tag, ensuring that the deployment uses the exact images built by the CI pipeline.

### Helm Release Management

Helm also makes application lifecycle management easier.

```bash
# List Helm releases
helm list

# Check release status
helm status meditrack

# Upgrade the application
helm upgrade meditrack helm/meditrack

# Rollback to a previous revision
helm rollback meditrack 1

# Uninstall the application
helm uninstall meditrack
```

## Key decisions and lessons

- **Multi-stage frontend build:** Node builds the React app, and only the static `dist` output is copied into a small nginx image.

- **Secrets are never in the code or images.** The pipeline uses GitHub Secrets, and the backend gets its database URL from a Kubernetes Secret. GitHub's push protection once blocked a commit where I had pasted a token by mistake, so I rotated that token.

- **Commit SHA image tags** make every deployment traceable and allow exact rollbacks (`helm rollback`).

- **Vite bakes environment variables at build time**, so the frontend image is built with an empty `VITE_API_URL` and calls `/api` through the Ingress.

- **Ingress placement on kind:** the port mapping and the `ingress-ready` label are on the worker node, so traffic from the host reaches the ingress controller running there.

- **Case sensitivity:** a build that passed on Windows failed in the Linux container because of a file-name casing mismatch in an import.

- **Note on ingress-nginx:** the Kubernetes project retired it in March 2026. It is fine for this local demo, but for production I would use Gateway API or another maintained controller.

## Possible next steps

- Run in-cluster MongoDB with a StatefulSet and a PersistentVolume
- Provision a cloud cluster with Terraform and deploy from a GitHub-hosted runner
- Add automated tests to the pipeline
- Add monitoring with Prometheus and Grafana