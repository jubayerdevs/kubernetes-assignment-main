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
cd kubernetes-assignment
```

Create the working branch:

```bash
git checkout -b fix/jubayer-ahmed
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
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |
| 13 | | | | | |
| 14 | | | | | |
| 15 | | | | | |
| 16 | | | | | |
| 17 | | | | | |
| 18 | | | | | |
| 19 | | | | | |

## 8. Screenshots and Evidence

All screenshots are stored in the `screenshots/` directory.

| Screenshot | Description | Evidence |
|---|---|---|
| S1 | Successful `make up` | ![Make Up](screenshots/S1-make-up.png) |
| S2 | Kubernetes pods and services | ![Pods](screenshots/S2-pods-services.png) |
| S3 | Recreate deployment | ![Recreate](screenshots/S3-recreate.png) |
| S4 | Rolling Update | ![Rolling](screenshots/S4-rolling-update.png) |
| S5 | Failed v4 rollout and rollback | ![Rollback](screenshots/S5-rolling-rollback.png) |
| S6 | Blue/Green deployment | ![Blue Green](screenshots/S6-blue-green.png) |
| S7 | Canary traffic distribution | ![Canary](screenshots/S7-canary.png) |
| S8 | Bad Canary and abort | ![Bad Canary](screenshots/S8-bad-canary.png) |
| S9 | End-to-end test | ![E2E](screenshots/S9-e2e.png) |

## 9. End-to-End Testing

Execute:

```bash
make e2e
```

Expected result:

```text
ALL STRATEGIES PASSED
```

This confirms that all four deployment strategies behave as expected.

## 10. Git Commit History

The fixes were organized into individual commits to make the changes easier to review.

```bash
git log --oneline
```

## 11. Conclusion

This assignment provided practical experience in Kubernetes troubleshooting, container image building, deployment configuration, RBAC permissions, service discovery, pod readiness, traffic management and deployment strategies.

It also demonstrated the importance of monitoring actual application behavior instead of relying only on successful builds or Kubernetes resource creation.

**Repository:** https://github.com/jubayerdevs/kubernetes-assignment-main

**Author:** Jubayer Ahmed
