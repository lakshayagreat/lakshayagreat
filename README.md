<p align="center">
  <img src="header.svg" alt="Lakshaya Sharma, Associate DevOps Engineer" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lakshayasharma-devops/"><img src="https://img.shields.io/badge/LinkedIn-lakshayasharma--devops-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:lakshaya.sharma.dev@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-E5B45A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://lakshayagreat.github.io"><img src="https://img.shields.io/badge/Portfolio-Open%20the%20site-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio website"></a>
</p>

<h3 align="center">I turn manual work into automated, repeatable deployments on AWS.</h3>

<p align="center">
  <a href="#-about-me">About</a> •
  <a href="#-featured-projects">Projects</a> •
  <a href="#-project-gallery">Gallery</a> •
  <a href="#-problems-i-solved">Problems I solved</a> •
  <a href="#-skills">Skills</a> •
  <a href="#-lets-connect">Connect</a>
</p>

<p align="center">🎮 <a href="https://lakshayagreat.github.io"><b>Visit my portfolio</b></a>, where you can run a small Kubernetes cluster and play a DevOps snake game.</p>

## 👋 About Me

```yaml
name: Lakshaya Sharma
role: Associate DevOps Engineer
location: New Delhi, India
cloud: AWS
builds_with: [Terraform, Docker, Kubernetes, GitHub Actions]
learning: [Prometheus, Grafana, Ansible, Argo CD]
rule: If I do it twice, I automate it
```

I learn by building. I take a small app and work through everything around it: the container, the cloud setup, the pipeline, the logs and the backups. When something breaks, I find out why and write down the fix.

## 🚀 What I'm Doing Now

- 🎫 **Building DeskOps**, an IT ticketing platform on Amazon EKS
- 🌱 **Learning** Prometheus, Grafana, Ansible and Argo CD
- 📍 **Based in** New Delhi, India

## 📈 At a Glance

<table align="center">
  <tr>
    <td align="center"><h2>5</h2>public<br>projects</td>
    <td align="center"><h2>2</h2>AWS setups built<br>with Terraform</td>
    <td align="center"><h2>4</h2>repos using<br>GitHub Actions</td>
    <td align="center"><h2>0</h2>AWS keys stored<br>in pipelines</td>
  </tr>
</table>

## 🏆 Featured Projects

*Tap a project to see how it works.*

<details open>
<summary><b>🎫 DeskOps: IT ticketing platform on Kubernetes (in progress)</b></summary>
<br>

Terraform creates the AWS setup, GitHub Actions builds and deploys the app, and the database is backed up to S3 every day.

```mermaid
flowchart LR
    DEV([💻 git push]) --> GH[🤖 GitHub Actions]
    GH -->|build and scan| ECR[(📦 Amazon ECR)]
    ECR --> EKS[☸️ Amazon EKS]
    EKS --> DB[(🐘 PostgreSQL)]
    DB -.daily backup.-> S3[(🪣 Amazon S3)]
```

`EKS` `Terraform` `Docker` `GitHub Actions` `Trivy` `PostgreSQL`

**What I built**

- ☁️ Network, EKS cluster, image registry, access roles and monitoring, all in Terraform modules
- 🤖 Pipelines that build the images, scan them with Trivy, push them to ECR and deploy to EKS
- 💾 Daily PostgreSQL backups to S3, with a restore workflow that I tested
- 🚨 Alerts for risky AWS actions, such as deleting a cluster or a storage bucket

**[👉 Open DeskOps](https://github.com/lakshayagreat/DeskOps)**

</details>

<details>
<summary><b>✅ Todo App on AWS: from git push to a running container</b></summary>
<br>

A full-stack app on ECS Fargate. Every push to `main` builds a new image and updates the service, with no stored AWS keys.

```mermaid
flowchart LR
    DEV([💻 git push]) --> GH[🤖 GitHub Actions]
    GH -->|build| ECR[(📦 Amazon ECR)]
    ECR --> ECS[🚢 ECS Fargate]
    ECS --> DB[(🗄️ DynamoDB)]
```

`ECS Fargate` `Terraform` `Docker` `GitHub Actions` `DynamoDB`

**What I built**

- ⚖️ A load balancer in front of the containers, across two Availability Zones
- 🏗️ The whole AWS setup in Terraform, so it can be removed and created again
- 🔑 Short-lived logins from GitHub to AWS instead of saved keys
- 🎭 An app role that allows only the database actions the app needs

*It is taken down now to avoid AWS costs. The screenshots below are from when it was live.*

**[👉 Open Todo App](https://github.com/lakshayagreat/todo-node-aws)**

</details>

## 🧪 More Projects

| Project | What it is | Built with |
|---|---|---|
| 🏎️ [**Velocity**](https://github.com/lakshayagreat/Static-velocity-site) | Website that is checked and deployed on every push. [See it live](https://lakshayagreat.github.io/Static-velocity-site/) | HTML, CSS, GitHub Actions |
| 🌦️ [**Weather App**](https://github.com/lakshayagreat/Django-weather-app) | Weather for any city, with automated tests | Django, Docker, Jenkins |
| 🔐 [**Amplify Todo**](https://github.com/lakshayagreat/amplify-vite-react-template) | Serverless app where users see only their own data | AWS Amplify, Cognito, React |

## 📸 Project Gallery

| ✅ Todo App running on AWS | 🤖 Its pipeline after a successful deploy |
|---|---|
| <a href="https://github.com/lakshayagreat/todo-node-aws"><img src="https://raw.githubusercontent.com/lakshayagreat/todo-node-aws/main/docs/screenshots/01-live-app.png" alt="Todo app running on AWS"></a> | <a href="https://github.com/lakshayagreat/todo-node-aws"><img src="https://raw.githubusercontent.com/lakshayagreat/todo-node-aws/main/docs/screenshots/05-github-actions-green.png" alt="GitHub Actions deploy finished successfully"></a> |

| 🏎️ Velocity | 🌦️ Weather App |
|---|---|
| <a href="https://lakshayagreat.github.io/Static-velocity-site/"><img src="https://raw.githubusercontent.com/lakshayagreat/Static-velocity-site/main/docs/screenshot.jpg" alt="Velocity website"></a> | <a href="https://github.com/lakshayagreat/Django-weather-app"><img src="https://raw.githubusercontent.com/lakshayagreat/Django-weather-app/main/docs/screenshot.png" alt="Weather app with sample data"></a> |

## 🔧 Problems I Solved

*Real issues from my projects. Tap to read.*

<details>
<summary><b>📦 The deploy could not find the right Docker image</b></summary>
<br>

- **Problem:** The DeskOps deploy has to pick the newest image from Amazon ECR, but the registry also held images without a tag, and those broke the lookup.
- **Fix:** I rewrote that step with `jq` to skip untagged images and choose the newest one built from a commit.
- **Learnt:** Check what an API really returns before building on it.

</details>

<details>
<summary><b>💨 Todos disappeared after every deployment</b></summary>
<br>

- **Problem:** The Todo App kept its data in memory, so each new container started empty.
- **Fix:** I moved the data to DynamoDB and gave the app only the permissions it needs.
- **Learnt:** Containers come and go, so data has to live outside them.

</details>

<details>
<summary><b>💾 A backup is only useful if it can be restored</b></summary>
<br>

- **Problem:** Daily database backups were running, but nothing proved that they worked.
- **Fix:** I added a restore workflow that confirms the backup file exists, restores it and then checks the tables.
- **Learnt:** Test the restore, not only the backup.

</details>

## 🧰 Toolbox

<p align="center">
  <img src="toolbox.svg" alt="AWS, Terraform, Kubernetes, Docker, GitHub Actions, Jenkins, Linux, Python, PostgreSQL, Git" width="100%">
</p>

## 💡 Skills

| Area | What I work with |
|---|---|
| ☁️ **AWS** | EKS, ECS Fargate, ECR, VPC, IAM, S3, DynamoDB, ALB, CloudWatch, CloudTrail, SNS |
| 🧱 **Infrastructure as Code** | Terraform modules |
| 🤖 **CI/CD** | GitHub Actions, Jenkins |
| 📦 **Containers** | Docker, Kubernetes |
| 🔐 **Security** | Short-lived logins (OIDC), least-privilege roles, image scanning |
| 💻 **Languages and tools** | Python, SQL, Linux, Git |

## 🌱 My Learning Path

- [x] Deploy containers on ECS Fargate
- [x] Set up a Kubernetes cluster on Amazon EKS with Terraform
- [x] Back up and restore a database on Kubernetes
- [ ] Go deeper into monitoring and alerts
- [ ] Strengthen cloud security across my projects

## 🐍 My Contributions

*A snake eats my GitHub contribution graph. It is redrawn every day by [GitHub Actions](.github/workflows/snake.yml).*

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lakshayagreat/lakshayagreat/output/snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lakshayagreat/lakshayagreat/output/snake-light.svg">
    <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/lakshayagreat/lakshayagreat/output/snake-dark.svg" width="100%">
  </picture>
</p>

## 🤝 Let's Connect

Want to talk about AWS, Terraform or one of these projects? Message me on [LinkedIn](https://www.linkedin.com/in/lakshayasharma-devops/) or [send an email](mailto:lakshaya.sharma.dev@gmail.com).

<p align="center"><b>Thanks for stopping by! ⭐ If a project helped you, a star is always welcome.</b></p>
