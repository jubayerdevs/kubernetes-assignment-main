# Kubernetes Assignment: Fix the Broken Deployment Strategies

**Author:** Jubayer Ahmed  
**Branch:** `fix/jubayer-ahmed`  
**Platform:** Kubernetes / Kind  
**Tools:** Docker, Go, Node.js, Kubernetes, kubectl, Make, Linux

## 1. Project Overview

This project demonstrates four Kubernetes deployment strategies using a live dashboard.

Each colored box represents an actual Kubernetes backend pod. The dashboard monitors pod status, application versions, colors and real traffic distribution.

The objective of this assignment was to identify and fix 19 intentional issues across the application source code, Dockerfiles, Kubernetes manifests, cluster configuration and frontend.

## 2. Technologies Used

- Kubernetes
- Kind (Kubernetes in Docker)
- Docker
- Go
- Node.js
- TypeScript
- Vite
- kubectl
- Linux
- Makefile
- YAML

## 3. Deployment Strategies

| Strategy | Description |
|---|---|
| Recreate | Terminates old pods before starting new pods |
| Rolling Update | Gradually replaces old pods with new pods |
| Blue/Green | Maintains two environments and switches traffic |
| Canary | Gradually introduces a new version to a percentage of users |

## 4. Environment Setup

Prerequisites:

- Docker
- Go 1.26
- Node.js 24
- kubectl
- Make
- jq
- Kind v0.33.0

Clone the repository:

```bash
git clone https://github.com/jubayerdevs/kubernetes-assignment-main.git
cd kubernetes-assignment-main
```

Switch to the existing working branch:

```bash
git fetch origin
git switch --track -c fix/jubayer-ahmed origin/fix/jubayer-ahmed
```

## 5. Deployment

Build and deploy the complete application:

```bash
make up
```

Open the dashboard:

```bash
make open
```

Dashboard URL:

http://localhost:30080

Check Kubernetes resources:

```bash
kubectl get nodes

kubectl get pods,svc -n color-demo

kubectl get deployments -n color-demo
```

## 6. Troubleshooting Approach

The following tools were used to identify and troubleshoot configuration problems:

```bash
docker build
docker run

kubectl get pods
kubectl describe pod
kubectl logs
kubectl get events
kubectl get endpoints
kubectl auth can-i

kubectl port-forward

curl
```

The architecture documentation was used as the reference for the expected application behavior.

## 7. Solution Details: 19 Problems

Each issue is documented with its file, root cause, correction and troubleshooting evidence.

| Problem # | File | Line(s) | What was wrong | How I fixed it | How I found it |
|---:|---|---:|---|---|---|
| 1 | `Makefile` | 9 | Namespace was misspelled as `color-demos`. | Changed it to `color-demo`. | Compared Makefile namespace with manifests. |
| 2 | `kind/cluster.yaml` | 12 | NodePort mapping targeted `30008`, not `30080`. | Mapped container port `30080` to host port `30080`. | Compared Kind mapping with dashboard Service NodePort. |
| 3 | `backend/config.go` | 24 | Backend defaulted to port `8000`; containers/probes use `8080`. | Changed default to `8080`. | Compared app default with container ports and probes. |
| 4 | `backend/Dockerfile` | 23 | Image set `COLOUR`, but app reads `COLOR`. | Corrected the environment variable to `COLOR`. | Matched Docker env with `LoadConfig`. |
| 5 | `backend/Dockerfile` | 25 | Binary copy path differed from the entrypoint path. | Copied binary to `/color-backend`. | Compared COPY destination with ENTRYPOINT. |
| 6 | `backend/app.go` | 49 | Error-rate comparison inverted the configured failure probability. | Fail when the random value is below `ErrorRate`. | Compared condition with documented error-rate meaning. |
| 7 | `dashboard/Dockerfile` | 27 | Static files were copied to `/static`, but `STATIC_DIR` pointed to `/web`. | Set `STATIC_DIR=/static`. | Compared copy destination with runtime setting. |
| 8 | `dashboard/Dockerfile` | 27 | Dashboard listened on `8081`, but Kubernetes exposes container port `8080`. | Set `LISTEN=:8080`. | Compared image environment with Deployment port. |
| 9 | `dashboard/config.go` | 28 | Default listen address did not match port `8080`. | Changed default to `:8080`. | Compared Go default with Deployment configuration. |
| 10 | `k8s/base/20-dashboard.yaml` | 38 | Prober called Service port `8080`; backend Service exposes port `80`. | Used `http://color-backend/api/color`. | Compared `TARGET_URL` with Service port mapping. |
| 11 | `k8s/base/10-dashboard-rbac.yaml` | 19 | Informer requires `watch` in addition to `get` and `list`. | Added `watch`. | Compared Role verbs with informer behavior. |
| 12 | `k8s/base/10-dashboard-rbac.yaml` | 14, 33 | RoleBinding referenced `pods-reader`, while Role is `pod-reader`. | Aligned `roleRef.name` to `pod-reader`. | Compared Role and RoleBinding names. |
| 13 | `k8s/strategies/blue-green/service.yaml` | 18 | Initial live Service selected green instead of blue. | Set initial selector to `slot: blue`. | Compared selector with blue Deployment and switch target. |
| 14 | `k8s/strategies/canary/deployment-canary.yaml` | 28 | Container was named `canary`, but Makefile updates container `app`. | Renamed container to `app`. | Compared with `kubectl set image` command. |
| 15 | `k8s/strategies/canary/service.yaml` | 16 | Service selected only stable pods, excluding canary. | Removed the track selector. | Compared selector with stable/canary pod labels. |
| 16 | `k8s/strategies/rolling/deployment.yaml` | 46 | Probe used `/ready`; backend route is `/readyz`. | Changed path to `/readyz`. | Compared probe with backend route registration. |
| 17 | `frontend/src/group.ts` | 17, 21 | Pods grouped by unique pod name instead of version. | Used `p.version` as the grouping key. | Traced grouping and version-panel rendering. |
| 18 | `frontend/src/socket.ts` | 4–6 | WebSocket URL omitted the page port, breaking NodePort connections. | Included `location.port` when present. | Compared browser URL with URL builder. |
| 19 | `README.md` | 55 | Clone instructions used a mismatched working-directory name. | Corrected folder and remote-branch checkout instructions. | Compared clone URL with subsequent shell commands. |

## 8. Screenshots and Evidence

Screenshots must be captured from the local Kind cluster after running each scenario. They are not included in this ZIP yet; the references below are a capture checklist, not completed evidence.

Save screenshots in `screenshots/`:

| Screenshot | Capture evidence |
|---|---|
| S1 `S1-make-up.png` | Successful `make up` output and dashboard-ready message |
| S2 `S2-pods-services.png` | `kubectl get pods,svc -n color-demo` |
| S3 `S3-recreate.png` | Recreate strategy and its transition |
| S4 `S4-rolling-update.png` | Old and new versions overlapping during rollout |
| S5 `S5-rolling-rollback.png` | Failed v4 rollout and successful rollback |
| S6 `S6-blue-green.png` | Blue/green pods and traffic after switching |
| S7 `S7-canary.png` | Stable/canary pods and traffic share |
| S8 `S8-bad-canary.png` | Bad canary errors followed by abort |
| S9 `S9-e2e.png` | Terminal output showing `ALL STRATEGIES PASSED` |

After capturing them, commit the files under `screenshots/` and confirm the links render in this README.

## 9. End-to-End Testing

Execute:

```bash
make e2e
```

Expected final line after a successful run:

```text
ALL STRATEGIES PASSED
```

This has not yet been verified in this editing environment. Run `make e2e` locally and capture the terminal output for S9.

## 10. Git Commit History

Review the changes with `git diff` and commit them after local validation.

```bash
git log --oneline
```

## 11. Conclusion

The code corrections are prepared, but local Kind execution and screenshots remain to be completed. This assignment provides practical experience in Kubernetes troubleshooting, container image building, deployment configuration, RBAC permissions, service discovery, pod readiness, traffic management and deployment strategies.

It also demonstrated the importance of monitoring actual application behavior instead of relying only on successful builds or Kubernetes resource creation.

**Repository:** https://github.com/jubayerdevs/kubernetes-assignment-main

**Author:** Jubayer Ahmed
