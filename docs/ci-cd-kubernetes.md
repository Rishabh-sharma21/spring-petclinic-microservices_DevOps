# CI/CD and Kubernetes Deployment

This project now has a complete GitHub Actions pipeline and a Helm chart for Kubernetes deployment.

## What gets deployed

The Helm chart deploys these workloads:

- `config-server` on port `8888`
- `discovery-server` on port `8761`
- `customers-service` on port `8081`
- `visits-service` on port `8082`
- `vets-service` on port `8083`
- `genai-service` on port `8084`
- `api-gateway` on port `8080`
- `admin-server` on port `9090`
- `tracing-server` on port `9411`

The service names intentionally match the Docker profile configuration used by the Spring applications.

The Config Server pulls configuration from the upstream Spring Petclinic config repository by default, so the cluster needs outbound access to GitHub. If your cluster cannot reach GitHub, configure Config Server with the `native` profile and mount/provide the config repository separately.

## Pipeline flow

The workflow is `.github/workflows/maven-build.yml`.

On pull requests:

1. Checks out the code.
2. Sets up Java 17.
3. Runs `./mvnw -B -ntp verify`.
4. Runs `helm lint` and `helm template` for the chart.

On pushes to `main` or version tags:

1. Runs the same verification jobs.
2. Builds all Spring Boot jars.
3. Builds and pushes all eight application images to GHCR.
4. Tags images with the short commit SHA.
5. Also tags images as `main` on the main branch, or with the Git tag on tag builds.

On manual runs with `deploy=true`:

1. Builds and pushes images.
2. Reads the Kubernetes kubeconfig from the `KUBE_CONFIG_B64` GitHub secret.
3. Runs `helm upgrade --install`.
4. Waits for the rollout and prints pod and service status.

## Required GitHub setup

### 1. Allow package publishing

The workflow uses the repository `GITHUB_TOKEN` to push images to GitHub Container Registry:

```text
ghcr.io/<github-owner>/spring-petclinic-api-gateway:<tag>
```

GHCR image paths are lower-case. The workflow lower-cases the owner automatically; use the lower-case owner value in manual Helm commands.

In GitHub, check:

- Repository settings -> Actions -> General -> Workflow permissions.
- Enable read and write permissions if your organization does not already allow package writes.

### 2. Add the kubeconfig secret

Create a repository secret named `KUBE_CONFIG_B64`.

PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.kube\config")) | Set-Clipboard
```

Bash:

```bash
base64 -w0 ~/.kube/config
```

Paste the result into the GitHub secret.

### 3. Optional private image pull secret

If your GHCR images are private, create a Kubernetes pull secret:

```bash
kubectl -n petclinic create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-user> \
  --docker-password=<github-token-with-read-packages>
```

When manually running the workflow, set `image_pull_secret` to:

```text
ghcr-pull-secret
```

### 4. Optional GenAI secret

The chart references `petclinic-ai` for AI provider credentials. The refs are optional, so the app can still start with the default demo OpenAI key behavior.

To provide real keys:

```bash
kubectl -n petclinic create secret generic petclinic-ai \
  --from-literal=openai-api-key=<openai-key> \
  --from-literal=azure-openai-key=<azure-key> \
  --from-literal=azure-openai-endpoint=<azure-endpoint>
```

## Run the deployment

In GitHub:

1. Open Actions.
2. Select `CI/CD`.
3. Click `Run workflow`.
4. Set `deploy` to `true`.
5. Pick a namespace, release name, API Gateway service type, and optional image pull secret.

For local Helm deployment after images already exist:

```bash
helm upgrade --install spring-petclinic deploy/helm/spring-petclinic \
  --namespace petclinic \
  --create-namespace \
  --set global.image.registry=ghcr.io \
  --set global.image.repositoryPrefix=<github-owner> \
  --set global.image.tag=<image-tag> \
  --wait \
  --timeout 15m
```

Open the application locally:

```bash
kubectl -n petclinic port-forward svc/api-gateway 8080:8080
```

Then browse to:

```text
http://localhost:8080
```

For a cloud load balancer, either run the workflow with `service_type=LoadBalancer` or set:

```bash
--set workloads.apiGateway.service.type=LoadBalancer
```

## Useful Helm overrides

Use a custom ingress:

```bash
helm upgrade --install spring-petclinic deploy/helm/spring-petclinic \
  --namespace petclinic \
  --create-namespace \
  --set global.image.repositoryPrefix=<github-owner> \
  --set global.image.tag=<image-tag> \
  --set ingress.enabled=true \
  --set ingress.className=nginx \
  --set ingress.hosts[0].host=petclinic.example.com
```

Disable GenAI if you do not want that service:

```bash
--set workloads.genaiService.enabled=false
```

Scale the API Gateway:

```bash
--set workloads.apiGateway.replicaCount=2
```
