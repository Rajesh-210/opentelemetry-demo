# OpenTelemetry Astronomy Shop — End-to-End DevSecOps Journey & Engineering Learnings

A complete, single-file record of what was built, every real-world infrastructure and CI/CD challenge solved, and the key DevSecOps learnings from deploying the **OpenTelemetry Astronomy Shop** microservices application on **AWS EC2, Jenkins, Docker, Helm, and Kubernetes**.

---

## 1. What We Built (End-to-End Architecture)

We transformed a multi-service cloud-native repository (`Rajesh-210/opentelemetry-demo`) into a fully automated, security-gated CI/CD and observability platform running on AWS EC2 (`98.130.85.188`):

    Developer Push (git push origin main)
           |
           v  [GitHub Webhook -> http://<EC2-IP>:8080/github-webhook/]
    +--------------------------------------------------------------------+
    |                    Jenkins Automated CI/CD Pipeline                |
    |                                                                    |
    |  Stage 1: Checkout & Secret Scan      --> Gitleaks                 |
    |  Stage 2: Detect Changed Services     --> git diff (incremental)   |
    |  Stage 3: Build & CVE Vulnerability   --> Docker + Trivy           |
    |  Stage 4: Registry Promotion          --> Docker Hub               |
    |  Stage 5: Kubernetes Rollout          --> Helm (values-lite.yaml)  |
    +--------------------------------------------------------------------+
           |
           v
    +--------------------------------------------------------------------+
    |               Kubernetes Cluster (Namespace: otel-demo)            |
    |                                                                    |
    |  * 15+ Polyglot Microservices (frontend, checkout, cart, payment,  |
    |    shipping, email, quote, product-catalog, ad, currency, etc.)    |
    |  * Unified Entrypoint: frontend-proxy (tunneled on port 8081)      |
    |  * Distributed Tracing: Jaeger UI (/jaeger/ui/)                    |
    |  * Metrics & Dashboards: Grafana (/grafana/)                       |
    +--------------------------------------------------------------------+

### Core Components Implemented
* **Event-Driven GitHub Webhook:** Automatically triggers Jenkins builds on every push to `main`.
* **Incremental Microservice Detection (`Stage 2`):** Inspects `git diff` across `src/` directories so only modified services are built, scanned, and deployed—reducing single-service pipeline runs to under 3 minutes.
* **Shift-Left Security Gates (`Stages 1 & 3`):**
  * **Gitleaks** scans commits for exposed secrets/tokens before builds start.
  * **Trivy** scans newly built container images for `HIGH`/`CRITICAL` CVEs prior to Docker Hub promotion.
* **Two-File Helm Deployment Strategy (`Stage 5`):** Combines a resource-tuned `values-lite.yaml` with a dynamically generated `image-overrides.yaml` to deploy verified Docker Hub tags (`docker.io/chilukurir/otel-demo-<service>:<sha>-<build>`) into the `otel-demo` Kubernetes namespace.
* **Full-Stack Observability:** End-to-end distributed traces (47+ spans across 8 microservices per checkout flow) verified in **Jaeger**, paired with **Grafana** dashboards and the live **Astronomy Shop** storefront.

---

## 2. Real-World Problems Encountered & How We Solved Them

| # | Challenge / Error Encountered | Root Cause | Resolution Applied |
| :--- | :--- | :--- | :--- |
| **1** | **CVEs blocking Trivy security scans** (`email` Ruby vulnerabilities & Windows `cross-spawn` CVEs) | Base image packages in `email` had unpatched Ruby advisories, and `cross-spawn` triggered Windows-specific CVE alerts irrelevant to Linux containers. | Patched the `email` service dependencies and added targeted `.trivyignore` entries for non-applicable Windows CVEs while preserving strict `HIGH`/`CRITICAL` gating. |
| **2** | **`helm repo add` worked in Jenkins but failed in SSH (`Error: repo open-telemetry not found`)** | Helm stores repository indexes per Linux user (`~/.config/helm/repositories.yaml`). Jenkins ran as `jenkins`, while manual debugging ran as `ubuntu`. | Added and updated the `open-telemetry` Helm repo under the `ubuntu` user as well (`helm repo add` + `helm repo update`). |
| **3** | **Helm Schema Validation Error (`at '/components/flagd-ui/useDefault': got boolean, want object`)** | The OpenTelemetry Helm chart enforces strict JSON schema validation (`values.schema.json`). Setting `useDefault: false` failed because `useDefault` expects a map/object. | Updated `/var/lib/jenkins/values-lite.yaml` to pass `useDefault: { env: true }` under `flagd-ui`. |
| **4** | **Helm `--wait` Timeout (`Error: context deadline exceeded`) & Pod Failures** | `kubectl get events` revealed three cascading issues on the 2-vCPU / 8 GB EC2 node: (1) `no space left on device` inside Minikube containerd storage; (2) `Insufficient cpu / memory` leaving `grafana` `Pending` and crashing `opensearch-0`; (3) `accounting`, `checkout`, `fraud-detection`, and `shipping` stuck in `Init:0/1` waiting on `kafka`. | Reclaimed disk space via `docker system prune -af` and `minikube ssh -- "sudo crictl rmi --prune"`, disabled heavy optional components (`opensearch`, `chatbot`, `agent`, `mcp`, `telemetry-docs`, `opamp-server`, `flagd-ui`, `load-generator`) in `values-lite.yaml`, and allowed `kafka` and `grafana` to start cleanly. |
| **5** | **Helm `--set` Parser Crash (`unable to parse key: interface conversion: interface {} is nil`)** | Dynamically concatenating dozens of `--set` flags in shell variables introduced whitespace/parsing edge cases in Helm's `--set` parser. | Replaced `--set` string concatenation with a clean two-file YAML approach (`-f values-lite.yaml -f image-overrides.yaml`). |
| **6** | **Groovy `MissingPropertyException: No such property: overrideYaml`** | In `Jenkinsfile` Stage 5, `overrideYaml` was appended inside a `script` block without being initialized first, and empty `TARGET_SERVICES` risked wiping live image tags. | Moved `image-overrides.yaml` generation into a self-contained `sh` step that only creates and passes `-f image-overrides.yaml` when `TARGET_SERVICES` is non-empty. |
| **7** | **Port `8080` Collision During SSH Port-Forwarding (`bind: address already in use`)** | Jenkins already occupies port `8080` on the EC2 host (`127.0.0.1:8080`), preventing `kubectl port-forward` from binding to `8080`. | Mapped local port `8081` to container port `8080` (`ssh -i open.pem -L 8081:localhost:8081 ubuntu@<IP> "kubectl port-forward -n otel-demo svc/frontend-proxy 8081:8080"`), keeping Jenkins on `8080` and the app on `8081`. |
| **8** | **GitHub Webhook Delivery Failure (`failed to connect to host`)** | GitHub's webhook servers could not reach `http://<EC2-IP>:8080/github-webhook/` because port `8080` was restricted in AWS Security Groups. | Opened inbound TCP port `8080` (`0.0.0.0/0`) in the EC2 Security Group, redelivered the webhook `ping` (`200 OK`), and verified automatic builds on `git push`. |

---

## 3. Key Engineering Learnings

1. **Incremental CI/CD Saves Massive Compute Time in Monorepos:** Rebuilding 15+ polyglot microservices (Go, Python, Java, Node.js, .NET, Ruby, Rust, C++) on every commit is slow and expensive. Detecting changed folders via `git diff` ensures single-service commits build, scan, and deploy in ~2.5 minutes.
2. **Shift-Left Security Must Be Pragmatic:** Automated Gitleaks and Trivy gates catch real secrets and critical vulnerabilities early, while `.trivyignore` lets teams document and suppress false-positive/OS-irrelevant CVEs without disabling security checks globally.
3. **Prefer YAML Values Files Over Dynamic `--set` Flags in Helm:** Generating a structured `image-overrides.yaml` file in CI/CD avoids shell-quoting bugs, satisfies strict Helm `values.schema.json` validation, and produces auditable deployment artifacts.
4. **Right-Sizing Observability Stacks for Resource-Constrained Nodes:** Full observability + AI demo suites easily overwhelm a 2-vCPU / 8 GB node. Disabling non-essential components (`opensearch`, AI agents, load generators) preserves core business services alongside **Jaeger** and **Grafana** with zero OOMKills or CPU starvation.
5. **Distributed Tracing Validates True Microservice Health:** Seeing a pod in `Running` state only proves the container started. Placing a live order in the Astronomy Shop and inspecting the resulting 47-span waterfall trace in **Jaeger** confirmed real cross-service communication (`frontend-proxy` -> `frontend` -> `checkout` -> `cart` / `quote` / `shipping` / `email`).

---

## 4. Quick Reference Commands

### Access Live Dashboards (Run from Local Machine)
    ssh -i open.pem -L 8081:localhost:8081 ubuntu@98.130.85.188 "kubectl port-forward --namespace otel-demo svc/frontend-proxy 8081:8080"

* **Astronomy Shop Storefront:** `http://localhost:8081/`
* **Grafana Dashboards:** `http://localhost:8081/grafana/`
* **Jaeger Distributed Tracing:** `http://localhost:8081/jaeger/ui/`
* **Jenkins CI/CD Dashboard:** `http://98.130.85.188:8080/`

### Cluster & Helm Verification (Run on EC2)
    kubectl get pods -n otel-demo
    helm status my-otel-demo -n otel-demo
