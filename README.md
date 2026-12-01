# vProfile - CI/CD Pipelines (Jenkins, GitHub Actions, ArgoCD)

CI/CD for a Java web app (Spring MVC, Tomcat) running on Kubernetes. I built three pipelines for the same app:

1. Jenkins CI/CD - Jenkins on Kubernetes builds the app, pushes the image and does a rolling update with kubectl
2. Jenkins CI + ArgoCD - Jenkins builds and pushes the image, then updates the GitOps repo and ArgoCD deploys it
3. GitHub Actions CI + ArgoCD - same idea but the CI part runs on GitHub Actions

GitOps repo (watched by ArgoCD): [vprofile-k8s-gitops](https://github.com/amabdelhameed12/vprofile-k8s-gitops)

The app source is the open source [vprofile project](https://github.com/hkhcoder/vprofile-project). My work is the Dockerfile, the Jenkins and GitHub Actions pipelines and the GitOps flow. This was part of the Senior Academy DevOps workshop (2026).

## Flow

```mermaid
flowchart LR
    Dev[git push] --> CI{CI}
    CI -->|Jenkins / GitHub Actions| B[mvn package]
    B --> I[build image<br/>Kaniko / docker build-push]
    I --> H[(Docker Hub<br/>ahmed17793/vprofileapp:BUILD)]
    I --> G[update image tag in<br/>vprofile-k8s-gitops]
    G --> A[ArgoCD sync]
    A --> K[Kubernetes deployment]
```

## Files

| File | What it does |
|------|--------------|
| `Dockerfile` | Tomcat 9 / JRE 11 image, copies the built WAR as ROOT.war |
| `Jenkinsfile` | CI on a Kubernetes agent pod: maven build, Kaniko build & push to Docker Hub, then updates the image tag in the GitOps repo |
| `Jenkinsfile-cd` | CD job: `kubectl set image` + `rollout status` (rolling update) |
| `.github/workflows/ci-pipeline.yml` | GitHub Actions CI: maven build, push image, update the GitOps repo |

## Jenkins setup notes

- Jenkins runs inside the cluster and uses dynamic agent pods (maven, kaniko, git containers)
- Kaniko builds the image without Docker daemon, Docker Hub creds come from a k8s secret (`dockerhub-secret`)
- Maven cache is mounted from the host (`/tmp/m2-cache`) so builds don't download everything every time
- GitHub token is stored in Jenkins credentials (`github-credentials`) for pushing to the GitOps repo
- Commits from the pipeline have `[skip ci]` so they don't trigger another build

## GitHub Actions secrets

`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GIT_ACCESS_TOKEN`

## Problems I faced

- Jenkins agent pods were getting OOM killed and some stayed Pending, had to tune requests/limits on each container
- Git checkout failed with an RPC error inside the agent, fixed with a shallow clone
- Kaniko push failed with the remote layer cache flag, removed it
- The CD pod needed a kubectl image that actually has kubectl in the path (switched to `dtzar/helm-kubectl`)

It took 22 failed builds before the Jenkins pipeline went green, here's the build history:

<img src="screenshots/jenkins-build-history.jpg" width="320">

You can also see the pipelines actually ran in the GitOps repo history, the image tag commits come from `jenkins-bot` and `github-actions[bot]`.

## Other folders

`vagrant/`, `ansible/` and `src/` came with the original project.
