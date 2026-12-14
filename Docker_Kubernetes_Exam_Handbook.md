# Docker & Kubernetes Practical Exam Handbook
## Complete syntax patterns, ready-to-copy files, commands, and question-solving method

**Prepared from your CS305E sample paper (Section B only).** MCQs are intentionally excluded. The sample paper's practical pattern is the core: Dockerfile, `.dockerignore`, Compose, Docker commands, ConfigMap, Deployment, Service correction, kubectl commands, probes, resources, rolling updates, HPA, KEDA Cron scaling, and Helm.

> **Copy/paste rule:** YAML and Dockerfile examples are provided in fenced code blocks. Copy only the code inside a block. Use spaces, never tabs. Keep indentation exactly as shown. Replace only clearly marked placeholders such as `<your-image>`.

---

# 1. How to approach any practical question

1. Identify the resource/file requested: Dockerfile, Compose YAML, Kubernetes manifest, HPA, ScaledObject, Helm values/template, or command.
2. Extract every required name, image, port, replica count, environment variable, volume, selector, and limit.
3. Write the smallest valid file that satisfies every requirement. Do not add unnecessary fields in an exam.
4. For Kubernetes, check the relationship between labels and selectors, and between Service `targetPort` and container port.
5. For YAML, check indentation and spelling. YAML is whitespace-sensitive.
6. For Docker, distinguish **image build time** from **container run time**.
7. For Kubernetes, distinguish **containerPort**, **Service port**, **targetPort**, and **nodePort**.

## Sample-paper map (Section B only)

| Sample-paper task | What you must be able to write |
|---|---|
| Q1(a) | Dockerfile: base image, WORKDIR, dependency layer, non-root user, EXPOSE, CMD |
| Q1(b) | `.dockerignore` |
| Q1(c) | Compose web + Redis, environment, dependency, named volume, custom network |
| Q1(d) | build, run, logs, push, Compose up |
| Q2(a) | ConfigMap |
| Q2(b) | Deployment with replicas, labels/selectors, image, port, envFrom |
| Q2(c) | NodePort Service and error correction |
| Q2(d) | apply, get pods, scale, rollout undo |
| Q3(a-c) | liveness/readiness probes, requests/limits, rolling update |
| Q3(d) | HPA autoscaling/v2 |
| Q3(e) | KEDA cron ScaledObject |
| Q3(f) | Helm values, template expressions, install command |

---

# PART A — DOCKER

# 2. Docker fundamentals you must distinguish

- **Image:** read-only packaged template used to create containers.
- **Container:** running (or stopped) instance of an image.
- **Dockerfile:** instructions used to build an image.
- **Registry:** stores and distributes images, e.g. Docker Hub.
- **Volume:** persistent data managed by Docker.
- **Network:** lets containers communicate.
- **Compose:** defines and runs a multi-container application from one YAML file.

Typical flow:

```text
Source code + Dockerfile
        |
        | docker build
        v
      Image
        |
        | docker run
        v
    Container
        |
        +---- port mapping ----> Host/browser
        |
        +---- volume ----------> Persistent data
```

## 2.1 Important Docker syntax: image vs container

```bash
docker images
docker ps
docker ps -a
docker pull nginx:alpine
docker run nginx:alpine
```

- `docker images` lists images.
- `docker ps` lists running containers.
- `docker ps -a` lists all containers, including stopped ones.
- `docker pull` downloads an image.
- `docker run` creates and starts a container.

# 3. Dockerfile — syntax reference

A Dockerfile is a sequence of instructions. Each instruction creates or affects an image build layer.

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Base image | `FROM python:3.12-slim` |
| `WORKDIR` | Working directory | `WORKDIR /app` |
| `COPY` | Copy files from build context | `COPY . .` |
| `ADD` | Copy plus extra features (archives/URLs) | `ADD app.tar /app/` |
| `RUN` | Execute command during image build | `RUN pip install -r requirements.txt` |
| `ENV` | Set environment variable | `ENV PORT=5000` |
| `ARG` | Build-time variable | `ARG VERSION=1.0` |
| `EXPOSE` | Document intended container port | `EXPOSE 5000` |
| `USER` | Set runtime user | `USER appuser` |
| `CMD` | Default command; easy to override | `CMD ["python", "app.py"]` |
| `ENTRYPOINT` | Main executable | `ENTRYPOINT ["python"]` |
| `VOLUME` | Declare mount point | `VOLUME ["/data"]` |
| `LABEL` | Add image metadata | `LABEL app="visit-app"` |
| `HEALTHCHECK` | Container health instruction | `HEALTHCHECK CMD curl -f http://localhost:5000/health || exit 1` |
| `SHELL` | Change shell used by shell-form instructions | `SHELL ["/bin/bash", "-c"]` |
| `STOPSIGNAL` | Set stop signal | `STOPSIGNAL SIGTERM` |

## 3.1 Most important Dockerfile exam pattern (Python/Flask)

Given:
- `app.py`
- `requirements.txt`
- Python app listens on port 5000
- Use `python:3.12-slim`
- Install dependencies so changing only `app.py` does not reinstall libraries
- Run as non-root `appuser`

**File: `q1/Dockerfile`**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["python", "app.py"]
```

### Why this order matters

1. `COPY requirements.txt .` copies dependency definitions first.
2. `RUN pip install ...` installs libraries in a separate cached layer.
3. `COPY app.py .` copies application code afterward.
4. If only `app.py` changes, Docker can reuse the dependency-install layer.
5. `USER appuser` avoids running the application as root.
6. `EXPOSE 5000` documents the application port. It does **not** publish the port to your laptop.
7. `CMD` starts the application when the container starts.

**Common alternative:** if the app has multiple source files, use `COPY . .` after installing dependencies. Keep `.dockerignore` to avoid copying unwanted files.

## 3.2 Node.js Dockerfile pattern

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ENV NODE_ENV=production
EXPOSE 3000

CMD ["npm", "start"]
```

## 3.3 Java JAR Dockerfile pattern

```dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/app.jar app.jar

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

## 3.4 Multi-stage Dockerfile pattern

Use this when one stage compiles/builds and a smaller stage runs the output.

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## 3.5 `CMD` vs `ENTRYPOINT`

```dockerfile
CMD ["python", "app.py"]
```

```dockerfile
ENTRYPOINT ["python"]
CMD ["app.py"]
```

- `CMD` provides the default command/arguments and is commonly overridden by `docker run IMAGE <command>`.
- `ENTRYPOINT` defines the main executable. With the second example, extra arguments are passed to Python.
- Prefer JSON/exec form in exams and production examples. It handles signals more predictably than shell form.

# 4. `.dockerignore`

This file excludes local files from the Docker build context.

**File: `q1/.dockerignore`**

```dockerignore
.git
__pycache__/
*.pyc
.env
.venv/
node_modules/
```

If the question asks for exactly three examples, any three sensible exclusions such as `.git`, `.env`, and `__pycache__/` are enough.

More common entries:

```dockerignore
.git/
.gitignore
.env
.env.*
__pycache__/
*.py[cod]
.venv/
venv/
node_modules/
dist/
build/
coverage/
.DS_Store
```

Do not ignore a file that the Dockerfile needs to copy, such as `requirements.txt`.

# 5. Docker commands — exam command bank

## 5.1 Build and inspect

```bash
docker build -t student/visit-app:1.0 .
docker build -f Dockerfile -t myapp:1.0 .
docker images
docker image inspect student/visit-app:1.0
docker history student/visit-app:1.0
```

- `-t` gives the image a name and tag.
- `.` is the build context (current directory).
- `-f` selects a Dockerfile path.

## 5.2 Run containers

```bash
docker run nginx
docker run -d --name web nginx
docker run -d --name visit -p 8080:5000 student/visit-app:1.0
docker run -it ubuntu:24.04 bash
docker run --rm alpine:3.20 echo "Hello"
docker run -d --name web -e APP_MESSAGE=Welcome -p 8080:5000 student/visit-app:1.0
```

Remember: `-p HOST_PORT:CONTAINER_PORT`.

## 5.3 Container management and debugging

```bash
docker ps
docker ps -a
docker logs visit
docker logs -f visit
docker logs --tail 100 visit
docker inspect visit
docker exec -it visit sh
docker exec -it visit bash
docker stats
docker top visit
docker port visit
docker diff visit
```

## 5.4 Stop, start, restart, remove

```bash
docker stop visit
docker start visit
docker restart visit
docker pause visit
docker unpause visit
docker kill visit
docker rm visit
docker rm -f visit
```

`docker rm` removes a container, not the image. `docker rm -f` force-removes a running container.

## 5.5 Image and registry operations

```bash
docker login
docker tag visit-app:1.0 student/visit-app:1.0
docker push student/visit-app:1.0
docker pull student/visit-app:1.0
docker save -o visit-app.tar student/visit-app:1.0
docker load -i visit-app.tar
docker rmi student/visit-app:1.0
```

## 5.6 Volumes

```bash
docker volume create redis-data
docker volume ls
docker volume inspect redis-data
docker run -d --name redis -v redis-data:/data redis:7-alpine
docker volume rm redis-data
```

`redis-data:/data` means named Docker volume `redis-data` is mounted at `/data` inside the container.

## 5.7 Networks

```bash
docker network create appnet
docker network ls
docker network inspect appnet
docker run -d --name redis --network appnet redis:7-alpine
docker network connect appnet visit
docker network disconnect appnet visit
docker network rm appnet
```

Containers on the same user-defined network can generally reach each other using container/service names as DNS names.

## 5.8 Cleanup commands — understand before using

```bash
docker container prune
docker image prune
docker volume prune
docker network prune
docker system df
docker system prune
```

Prune commands delete unused resources. Do not use them blindly when data matters.

# 6. Docker Compose — full syntax pattern

Compose describes multiple services, networks, and volumes in one YAML file. The common filename is `compose.yaml` or `docker-compose.yml`.

## 6.1 Sample-paper complete answer

**File: `q1/docker-compose.yml`**

```yaml
services:
  web:
    build: .
    ports:
      - "8080:5000"
    environment:
      REDIS_HOST: redis
      APP_MESSAGE: Welcome
    depends_on:
      - redis
    networks:
      - appnet

  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data
    networks:
      - appnet

volumes:
  redis-data:

networks:
  appnet:
```

### Requirement-to-syntax mapping

| Requirement | Compose syntax |
|---|---|
| Build web from current folder | `build: .` |
| Host 8080 to container 5000 | `"8080:5000"` |
| Set environment variables | `environment:` |
| Start web after Redis is started | `depends_on:` |
| Redis image | `image: redis:7-alpine` |
| Persistent Redis data | `redis-data:/data` |
| Named volume declaration | top-level `volumes:` |
| Both services use own network | `networks: - appnet` |
| Declare custom network | top-level `networks:` |

`depends_on` controls startup ordering; by itself it does not guarantee that Redis is ready to accept connections. A healthcheck plus a supported condition can be used when readiness ordering is required.

## 6.2 Compose syntax patterns

### Build from a Dockerfile

```yaml
services:
  app:
    build: .
```

### Build with a specific Dockerfile

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
```

### Use a prebuilt image

```yaml
services:
  web:
    image: nginx:alpine
```

### Ports

```yaml
ports:
  - "8080:80"
  - "8443:443"
```

### Environment variables — mapping form

```yaml
environment:
  APP_MODE: production
  PORT: "5000"
```

### Environment variables — list form

```yaml
environment:
  - APP_MODE=production
  - PORT=5000
```

### Load variables from file

```yaml
env_file:
  - .env
```

### Volumes

```yaml
volumes:
  - app-data:/var/lib/app
  - ./config:/app/config:ro
```

### Restart policy

```yaml
restart: unless-stopped
```

Other common values: `no`, `always`, `on-failure`.

### Command and entrypoint

```yaml
command: ["python", "app.py"]
```

```yaml
entrypoint: ["python"]
command: ["app.py"]
```

### Healthcheck

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
  interval: 30s
  timeout: 5s
  retries: 3
  start_period: 10s
```

### Resource limits (Compose support depends on runtime/deployment mode)

```yaml
services:
  app:
    mem_limit: 256m
    cpus: 0.50
```

### Full Compose skeleton

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: my-app
    ports:
      - "8080:5000"
    environment:
      APP_MODE: production
    env_file:
      - .env
    volumes:
      - app-data:/app/data
    depends_on:
      - db
    networks:
      - backend
    restart: unless-stopped

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend

volumes:
  app-data:
  db-data:

networks:
  backend:
    driver: bridge
```

For real projects, do not commit real passwords in Compose files. Use secrets or an appropriate secret manager.

## 6.3 Compose commands

```bash
docker compose up
docker compose up -d
docker compose up --build -d
docker compose down
docker compose down -v
docker compose ps
docker compose logs
docker compose logs -f web
docker compose exec web sh
docker compose build
docker compose pull
docker compose restart web
docker compose stop
docker compose start
docker compose config
```

- `up -d`: create/start in background.
- `up --build -d`: build images and start in background.
- `down`: stop and remove Compose containers/network.
- `down -v`: also removes declared named and anonymous volumes; data can be lost.
- `config`: validate/render the Compose configuration.

# PART B — KUBERNETES

# 7. Kubernetes fundamentals and object relationships

- **Cluster:** control plane plus worker nodes.
- **Pod:** smallest deployable unit; contains one or more tightly coupled containers.
- **Deployment:** manages ReplicaSets and keeps the desired number of Pods running.
- **ReplicaSet:** maintains a specified number of matching Pods.
- **Service:** stable network endpoint for a changing set of Pods.
- **ConfigMap:** non-secret configuration.
- **Secret:** sensitive configuration; base64 encoding is not encryption by itself.
- **Namespace:** logical grouping of Kubernetes objects.
- **Ingress:** HTTP/HTTPS routing into cluster Services, normally through an Ingress controller.
- **HPA:** adjusts replica count based on metrics such as CPU/memory.
- **KEDA ScaledObject:** event-driven scaling, including cron schedules and scaling to zero for supported scalers.
- **Helm:** package manager using charts and templates for Kubernetes resources.

Typical relationship:

```text
Deployment
   |
   v
ReplicaSet
   |
   +---- Pod
   +---- Pod
   +---- Pod

Service selector: app=visit-app
   |
   +---- routes traffic to matching ready Pods
```

# 8. Kubernetes YAML structure

Most manifests follow this structure:

```yaml
apiVersion: <API_VERSION>
kind: <RESOURCE_KIND>
metadata:
  name: <RESOURCE_NAME>
  namespace: <NAMESPACE>
  labels:
    key: value
spec:
  # resource-specific configuration
```

Common API versions used in this handbook:

| Resource | apiVersion |
|---|---|
| Pod, Service, ConfigMap, Secret, Namespace, PersistentVolumeClaim | `v1` |
| Deployment, ReplicaSet, StatefulSet, DaemonSet | `apps/v1` |
| HPA | `autoscaling/v2` |
| Ingress | `networking.k8s.io/v1` |
| CronJob | `batch/v1` |
| KEDA ScaledObject | `keda.sh/v1alpha1` (depends on installed KEDA CRD) |

# 9. ConfigMap

A ConfigMap stores non-sensitive key/value configuration.

## 9.1 Sample-paper answer

**File: `q2/configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: visit-config
data:
  APP_MESSAGE: "Welcome"
  REDIS_HOST: "redis"
```

## 9.2 Use ConfigMap values in a Pod

### Option A — import all keys using `envFrom`

```yaml
envFrom:
  - configMapRef:
      name: visit-config
```

### Option B — import individual keys using `valueFrom`

```yaml
env:
  - name: APP_MESSAGE
    valueFrom:
      configMapKeyRef:
        name: visit-config
        key: APP_MESSAGE
  - name: REDIS_HOST
    valueFrom:
      configMapKeyRef:
        name: visit-config
        key: REDIS_HOST
```

### Create ConfigMap from command line

```bash
kubectl create configmap visit-config --from-literal=APP_MESSAGE=Welcome --from-literal=REDIS_HOST=redis
kubectl create configmap app-config --from-file=app.properties
kubectl get configmaps
kubectl describe configmap visit-config
kubectl get configmap visit-config -o yaml
```

Do not put passwords/API keys in a ConfigMap. Use a Secret or external secret manager.

# 10. Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  DB_USER: appuser
  DB_PASSWORD: replace-this
```

Use it in a Pod:

```yaml
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secret
        key: DB_PASSWORD
```

Commands:

```bash
kubectl create secret generic app-secret --from-literal=DB_PASSWORD='replace-this'
kubectl get secrets
kubectl describe secret app-secret
```

Kubernetes Secret values are commonly base64-encoded in manifests/API representation. Base64 is encoding, not encryption. Enable encryption at rest and restrict RBAC access in real clusters.

# 11. Pod — basic manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Useful Pod fields:

```yaml
spec:
  restartPolicy: Always
  containers:
    - name: app
      image: student/visit-app:1.0
      imagePullPolicy: IfNotPresent
      ports:
        - name: http
          containerPort: 5000
          protocol: TCP
```

Common `imagePullPolicy` values: `Always`, `IfNotPresent`, `Never`. If a tag is omitted or is `latest`, Kubernetes commonly defaults to `Always`; pin explicit versions for predictable deployments.

# 12. Deployment — most important Kubernetes exam template

## 12.1 Sample-paper answer

**File: `q2/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: visit-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: visit-app
  template:
    metadata:
      labels:
        app: visit-app
    spec:
      containers:
        - name: web
          image: student/visit-app:1.0
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: visit-config
```

### The critical selector rule

These two values must match exactly:

```yaml
spec:
  selector:
    matchLabels:
      app: visit-app
```

```yaml
template:
  metadata:
    labels:
      app: visit-app
```

If the Deployment selector does not match Pod-template labels, the manifest is invalid or the controller cannot manage the intended Pods.

## 12.2 Deployment template with common options

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: web
          image: example/my-app:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 5000
          env:
            - name: MODE
              value: production
```

# 13. Service — ClusterIP, NodePort, LoadBalancer

A Service selects Pods using labels and gives them a stable endpoint.

## 13.1 ClusterIP (internal cluster access)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: visit-svc
spec:
  type: ClusterIP
  selector:
    app: visit-app
  ports:
    - port: 80
      targetPort: 5000
      protocol: TCP
```

## 13.2 NodePort (sample-paper requirement)

**File: `q2/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: visit-svc
spec:
  type: NodePort
  selector:
    app: visit-app
  ports:
    - port: 80
      targetPort: 5000
      nodePort: 30080
      protocol: TCP
```

### Understand the three port fields

| Field | Meaning in this example |
|---|---|
| `port: 80` | Port exposed by the Service inside the cluster |
| `targetPort: 5000` | Port on the selected Pod/container |
| `nodePort: 30080` | Port opened on each eligible node |

For the sample paper, the teammate's Service has three errors:
1. `type` is `ClusterIP`, but outside access via node port requires `NodePort`.
2. Selector is `app: visitapp`, but Deployment Pods have `app: visit-app`.
3. `targetPort` is `8080`, but the app listens on `5000`.

**Corrected Service:** use the NodePort manifest above. Add one-line comments above each corrected field if the question explicitly asks for comments.

## 13.3 LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: visit-lb
spec:
  type: LoadBalancer
  selector:
    app: visit-app
  ports:
    - port: 80
      targetPort: 5000
```

## 13.4 Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
      targetPort: 5432
```

# 14. Probes — liveness, readiness, startup

| Probe | Question it answers | What happens on failure |
|---|---|---|
| Liveness | Is the container still healthy/alive? | Kubelet restarts the container after configured failures |
| Readiness | Should this Pod receive Service traffic now? | Pod is marked not ready and removed from ready endpoints |
| Startup | Has a slow-starting app finished starting? | Liveness/readiness checks are held back until startup succeeds |

## 14.1 Sample-paper probe syntax

Add under the container in `spec.template.spec.containers`:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 10
  periodSeconds: 5

readinessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 5
```

## 14.2 Other probe types

### TCP socket

```yaml
livenessProbe:
  tcpSocket:
    port: 5000
  initialDelaySeconds: 10
  periodSeconds: 10
```

### Command/exec

```yaml
readinessProbe:
  exec:
    command:
      - sh
      - -c
      - test -f /tmp/ready
  periodSeconds: 5
```

### Startup probe

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 5000
  failureThreshold: 30
  periodSeconds: 10
```

A probe's `port` must be the port where the application actually listens. A successful HTTP health endpoint should return a successful HTTP status code.

# 15. CPU/memory requests and limits

Add under a container:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "250m"
    memory: "256Mi"
```

- `requests`: resources used for scheduling and resource guarantees/expectations.
- `limits`: maximum resource usage enforced by the runtime/kernel mechanisms.
- CPU `100m` = 0.1 CPU core.
- Memory units: `Mi` (mebibyte), `Gi` (gibibyte). CPU can be expressed as `500m` or `1`.

# 16. Rolling updates and rollback

Sample-paper requirement: at most one extra Pod and zero unavailable Pods.

Add under Deployment `spec`:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

- `maxSurge: 1`: at most one Pod above the desired replica count during the rollout.
- `maxUnavailable: 0`: do not intentionally make any desired replica unavailable during the rollout.
- This does not guarantee a successful deployment if the new application never becomes ready; readiness probes and capacity matter.

Useful commands:

```bash
kubectl rollout status deployment/visit-app
kubectl rollout history deployment/visit-app
kubectl rollout undo deployment/visit-app
kubectl rollout undo deployment/visit-app --to-revision=2
kubectl rollout restart deployment/visit-app
kubectl set image deployment/visit-app web=student/visit-app:1.1
```

# 17. Full Q3 Deployment — combine probes, resources, rolling update

**File: `q3/deployment.yaml`**

This is the Q2 Deployment with the Q3 additions. It includes ConfigMap environment variables as in Q2.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: visit-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: visit-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: visit-app
    spec:
      containers:
        - name: web
          image: student/visit-app:1.0
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: visit-config
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 5
            periodSeconds: 5
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
```

# 18. Horizontal Pod Autoscaler (HPA)

HPA changes the number of Pod replicas based on observed metrics. CPU utilization percentage is calculated relative to CPU **requests**, so set CPU requests on containers when using CPU utilization targets.

## 18.1 Sample-paper HPA answer

**File: `q3/hpa.yaml`**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: visit-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: visit-app
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

## 18.2 HPA with CPU and memory

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
```

Commands:

```bash
kubectl autoscale deployment visit-app --cpu-percent=70 --min=2 --max=8
kubectl get hpa
kubectl describe hpa visit-hpa
kubectl delete hpa visit-hpa
```

HPA needs a metrics source (commonly Metrics Server for CPU/memory resource metrics). A manifest can be syntactically correct while metrics remain unavailable if the cluster is not configured.

# 19. KEDA — event-driven scaling and Cron Scaler

KEDA extends Kubernetes autoscaling with event sources. It can scale workloads based on queue length, streams, databases, schedules, and other supported scalers. A ScaledObject targets a Deployment or StatefulSet.

## 19.1 Sample-paper KEDA Cron answer

Requirement:
- Target Deployment: `report-worker`
- Normal minimum: 1 Pod
- During 9 AM–5 PM daily: desired 5 Pods
- Timezone: Asia/Kolkata
- Maximum: 10

**File: `q3/scaledobject.yaml`**

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: report-scaler
spec:
  scaleTargetRef:
    name: report-worker
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
    - type: cron
      metadata:
        timezone: Asia/Kolkata
        start: "0 9 * * *"
        end: "0 17 * * *"
        desiredReplicas: "5"
```

Cron format:

```text
minute hour day-of-month month day-of-week
```

Examples:

| Schedule | Cron expression |
|---|---|
| Every day at 9:00 AM | `0 9 * * *` |
| Every day at 5:00 PM | `0 17 * * *` |
| Every 15 minutes | `*/15 * * * *` |
| Every Monday at 8:30 AM | `30 8 * * 1` |
| Every day at midnight | `0 0 * * *` |

For a KEDA cron scaler, `start` and `end` are the window boundaries. The `desiredReplicas` value is a string in scaler metadata. Make sure the KEDA CRDs/operator are installed; Kubernetes does not understand a custom resource until its CRD exists.

## 19.2 Generic KEDA queue-trigger pattern (illustrative)

The exact metadata depends on the scaler and backend:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-scaler
spec:
  scaleTargetRef:
    name: worker
  minReplicaCount: 0
  maxReplicaCount: 20
  triggers:
    - type: rabbitmq
      metadata:
        queueName: jobs
        mode: QueueLength
        value: "20"
```

Do not memorize this as universal syntax for every queue. Each KEDA scaler has its own required metadata and authentication configuration.

# 20. Helm — values and templates

Helm packages Kubernetes YAML as a **chart**. A chart typically contains:

```text
visit-chart/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml
    service.yaml
```

## 20.1 Sample-paper `values.yaml`

**File: `q3/values.yaml`**

```yaml
replicaCount: 3
imageTag: "1.0"
```

## 20.2 Deployment template lines

Inside `templates/deployment.yaml`:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: web
          image: student/visit-app:{{ .Values.imageTag }}
```

Helm template expressions use `{{ ... }}`. `.Values.replicaCount` reads `replicaCount` from values.

## 20.3 Minimal chart files

**`Chart.yaml`**

```yaml
apiVersion: v2
name: visit-chart
description: Helm chart for the visit application
type: application
version: 0.1.0
appVersion: "1.0"
```

**`values.yaml`**

```yaml
replicaCount: 3

image:
  repository: student/visit-app
  tag: "1.0"
  pullPolicy: IfNotPresent

service:
  type: NodePort
  port: 80
  targetPort: 5000
  nodePort: 30080
```

**`templates/deployment.yaml` (simplified)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 5000
```

## 20.4 Helm commands

```bash
helm create visit-chart
helm lint ./visit-chart
helm template visit ./visit-chart
helm install visit ./visit-chart
helm install visit ./visit-chart -f custom-values.yaml
helm upgrade visit ./visit-chart
helm upgrade --install visit ./visit-chart
helm list
helm status visit
helm history visit
helm rollback visit 1
helm uninstall visit
```

**Exact sample-paper install command:**

```bash
helm install visit ./visit-chart
```

# 21. Other Kubernetes resources worth knowing

These are common exam/lab patterns beyond the supplied paper.

## 21.1 Namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
```

## 21.2 PersistentVolumeClaim (PVC)

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Mount it in a Pod:

```yaml
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data
```

```yaml
volumeMounts:
  - name: data
    mountPath: /app/data
```

A PVC requests storage; a suitable StorageClass/provisioner or PersistentVolume must be available.

## 21.3 StatefulSet (stable identity/storage workloads)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
```

A production StatefulSet commonly uses `volumeClaimTemplates` and a headless Service.

## 21.4 DaemonSet (one Pod on each eligible node)

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: example/node-agent:1.0
```

## 21.5 Job

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-job
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo task-complete"]
```

## 21.6 CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-job
spec:
  schedule: "0 9 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: task
              image: busybox:1.36
              command: ["sh", "-c", "echo daily-task"]
```

## 21.7 Ingress (requires an Ingress controller)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: visit-svc
                port:
                  number: 80
```

# 22. kubectl command bank

## 22.1 Apply, inspect, delete

```bash
kubectl apply -f deployment.yaml
kubectl apply -f .
kubectl apply -f ./k8s/
kubectl get pods
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl get configmaps
kubectl get all
kubectl describe pod <pod-name>
kubectl describe deployment visit-app
kubectl get deployment visit-app -o yaml
kubectl delete -f deployment.yaml
kubectl delete pod <pod-name>
```

Sample-paper commands:
1. Apply every YAML file in current folder: `kubectl apply -f .`
2. List Pods: `kubectl get pods`
3. Scale Deployment to 5 replicas: `kubectl scale deployment visit-app --replicas=5`
4. Undo last rollout: `kubectl rollout undo deployment/visit-app`

## 22.2 Create resources imperatively

```bash
kubectl create deployment nginx --image=nginx:1.27
kubectl expose deployment nginx --port=80 --target-port=80
kubectl create namespace development
kubectl create configmap app-config --from-literal=MODE=production
kubectl create secret generic app-secret --from-literal=PASSWORD=example
```

## 22.3 Scale and rollout

```bash
kubectl scale deployment visit-app --replicas=5
kubectl rollout status deployment/visit-app
kubectl rollout history deployment/visit-app
kubectl rollout undo deployment/visit-app
kubectl rollout restart deployment/visit-app
kubectl set image deployment/visit-app web=student/visit-app:1.1
```

## 22.4 Logs and shell access

```bash
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl logs <pod-name> -c <container-name>
kubectl exec -it <pod-name> -- sh
kubectl exec -it <pod-name> -- bash
```

## 22.5 Troubleshooting

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get endpoints visit-svc
kubectl get endpointslices
kubectl top pods
kubectl top nodes
kubectl explain deployment.spec
kubectl explain service.spec.ports
```

`kubectl top` requires metrics support. `--previous` is useful when a container restarted and you need its previous logs.

# 23. YAML error checklist — use this before submitting

1. **Spaces, not tabs.** Use two spaces per nesting level consistently.
2. `apiVersion` is spelled exactly.
3. `kind` uses correct capitalization: `Deployment`, `Service`, `ConfigMap`, `HorizontalPodAutoscaler`, `ScaledObject`.
4. `metadata` and `spec` are at the correct root indentation.
5. Lists use a hyphen with a space: `- name: web`.
6. Container definitions are nested under `spec.template.spec.containers` for a Deployment.
7. Deployment selector equals Pod-template labels.
8. Service selector equals the labels on the Pods it should route to.
9. Service `targetPort` equals the application's listening port.
10. `nodePort` requires Service type `NodePort`; the requested node port must be in the cluster's configured range (commonly 30000–32767).
11. ConfigMap name and keys match what the Deployment references.
12. CPU/memory quantities are strings where useful, e.g. `"100m"`, `"128Mi"`.
13. HPA target Deployment name is correct and CPU requests are set.
14. KEDA `start`, `end`, and timezone are quoted strings.
15. Helm expressions use the correct `.Values` key and remain in the template file, not ordinary values YAML.
16. Docker Compose service names are siblings under `services:`.
17. Docker Compose named volumes are declared at the top level.
18. `EXPOSE` does not replace Docker `-p` or Compose `ports`.

# 24. Frequent mistakes and how to fix them

| Mistake | Why it is wrong | Correct approach |
|---|---|---|
| `targetPort: 8080` when app listens on 5000 | Service forwards to wrong port | `targetPort: 5000` |
| `selector: app: visitapp` vs Pod label `visit-app` | Service finds no matching Pods | Exact label match |
| `ClusterIP` with `nodePort` | Wrong Service type for NodePort access | `type: NodePort` |
| `EXPOSE 5000` assumed to publish host port | EXPOSE is documentation | `-p 8080:5000` |
| Installing dependencies after copying all source | Code edits may invalidate dependency layer | Copy dependency manifest and install first |
| Running as root | Unnecessary privilege | Create and switch to non-root user |
| Using ConfigMap for passwords | ConfigMap is not for secrets | Secret/external secret manager |
| HPA without CPU requests | CPU utilization target cannot be calculated as intended | Define CPU requests |
| Liveness probe used as readiness check | Can restart healthy but temporarily unready app | Use separate probes |
| `latest` image tag in production | Tag can point to different content later | Pin a version/immutable digest |
| `docker compose down -v` without thinking | Removes volumes and can delete data | Use `down` unless volume deletion is intended |

# 25. Exam practice: solve these without looking first

## Docker practice

1. Write a Dockerfile for a Flask app using `python:3.12-slim`, working directory `/app`, requirements installed before source code, non-root user `appuser`, port 5000, and `python app.py`.
2. Write `.dockerignore` with any five appropriate entries.
3. Write Compose YAML with `api` built from current folder, host port 8080 to container 5000, and `db` using `redis:7-alpine`. Put both on network `backend`.
4. Write the commands to build `student/api:2.0`, run it detached as `api1` on host port 9000, inspect logs, and push it.
5. Write a Compose command to start the application in the background.

## Kubernetes practice

6. Create ConfigMap `api-config` with `MODE=production` and `CACHE_HOST=redis`.
7. Create Deployment `api` with 4 replicas, matching label/selector `app: api`, image `student/api:2.0`, container port 5000, and ConfigMap environment variables.
8. Expose it with a NodePort Service on Service port 80, target port 5000, node port 30090.
9. Add HTTP readiness `/ready` every 10 seconds and liveness `/health` every 10 seconds, both on port 5000.
10. Set CPU request 200m, memory request 128Mi, CPU limit 500m, memory limit 512Mi.
11. Set rolling update `maxSurge: 1`, `maxUnavailable: 0`.
12. Create HPA min 2, max 10, CPU target 75%.
13. Create a KEDA cron scaler that targets `batch-worker`, min 1, desired 4 from 8 AM to 6 PM in Asia/Kolkata.
14. Write commands to apply all YAML files in a folder, list Pods, scale `api` to 6, and undo its rollout.
15. Write Helm values for 4 replicas and image tag `2.0`, then write the template expressions and install command.

---

# 26. Answer key for the practice set

## 1. Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --create-home appuser
USER appuser
EXPOSE 5000
CMD ["python", "app.py"]
```

## 2. `.dockerignore`

```dockerignore
.git/
.env
__pycache__/
*.pyc
.venv/
```

## 3. Compose

```yaml
services:
  api:
    build: .
    ports:
      - "8080:5000"
    networks:
      - backend

  db:
    image: redis:7-alpine
    networks:
      - backend

networks:
  backend:
```

## 4. Docker commands

```bash
docker build -t student/api:2.0 .
docker run -d --name api1 -p 9000:5000 student/api:2.0
docker logs api1
docker push student/api:2.0
```

## 5. Compose command

```bash
docker compose up -d
```

## 6. ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  MODE: "production"
  CACHE_HOST: "redis"
```

## 7. Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 4
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: web
          image: student/api:2.0
          ports:
            - containerPort: 5000
          envFrom:
            - configMapRef:
                name: api-config
```

## 8. NodePort Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  type: NodePort
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 5000
      nodePort: 30090
```

## 9–11. Additions under Deployment `spec`

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Under the container:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 5000
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 5000
  periodSeconds: 10

resources:
  requests:
    cpu: "200m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

## 12. HPA

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 75
```

## 13. KEDA cron

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: batch-worker-scaler
spec:
  scaleTargetRef:
    name: batch-worker
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
    - type: cron
      metadata:
        timezone: Asia/Kolkata
        start: "0 8 * * *"
        end: "0 18 * * *"
        desiredReplicas: "4"
```

## 14. kubectl commands

```bash
kubectl apply -f ./k8s/
kubectl get pods
kubectl scale deployment api --replicas=6
kubectl rollout undo deployment/api
```

## 15. Helm

`values.yaml`:

```yaml
replicaCount: 4
imageTag: "2.0"
```

Template lines:

```yaml
replicas: {{ .Values.replicaCount }}
image: student/api:{{ .Values.imageTag }}
```

Install:

```bash
helm install api ./visit-chart
```

---

# 27. Final one-page memory sheet

## Docker

```bash
docker build -t NAME:TAG .
docker run -d --name NAME -p HOST:CONTAINER IMAGE
docker logs NAME
docker exec -it NAME sh
docker push NAME:TAG
docker compose up -d
docker compose down
```

Dockerfile order to remember:

```dockerfile
FROM ...
WORKDIR ...
COPY dependency-file ...
RUN install-dependencies
COPY source-code ...
USER ...
EXPOSE ...
CMD [...]
```

## Kubernetes

```bash
kubectl apply -f .
kubectl get pods
kubectl describe pod POD
kubectl logs POD
kubectl scale deployment NAME --replicas=5
kubectl rollout undo deployment/NAME
```

Object API versions:

```yaml
# ConfigMap / Service
apiVersion: v1

# Deployment
apiVersion: apps/v1

# HPA
apiVersion: autoscaling/v2

# KEDA ScaledObject
apiVersion: keda.sh/v1alpha1
```

Port relationship:

```text
User -> NodeIP:30080 -> Service port 80 -> Pod targetPort 5000 -> App listens on 5000
```

Deployment relationship:

```text
Deployment selector == Pod template labels == Service selector
```

**If you remember only five checks:** labels match, target port matches the app, YAML indentation is correct, environment ConfigMap name/keys match, and Docker dependency layers are ordered correctly.

---

## Source alignment and scope note

This handbook follows the non-MCQ practical tasks in the uploaded **CS305E AI Powered CI/CD & Containerization End Semester Sample Paper**, pages 4–9. Additional Docker/Kubernetes patterns are included as broader study references, not as claims that every item appears in that paper. The exam says files are marked as written and nothing has to be run, so prioritize exact filenames, valid syntax, and correct indentation over memorizing commands that are not asked.
