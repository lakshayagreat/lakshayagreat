<p align="center">
  <img src="header.svg" alt="Lakshaya Sharma, Associate DevOps Engineer" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/lakshayasharma-devops/"><img src="https://img.shields.io/badge/LinkedIn-lakshayasharma--devops-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:lakshaya.sharma.dev@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-E5B45A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://lakshayagreat.github.io/Static-velocity-site/"><img src="https://img.shields.io/badge/Live%20demo-Velocity-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live demo"></a>
</p>

<h3 align="center">Hi 👋 I turn manual work into automated, repeatable deployments on AWS.</h3>

## 🚀 What I'm Doing Now

- 🎫 **Building DeskOps**, an IT ticketing platform on Amazon EKS
- 🌱 **Learning** Kubernetes on EKS, monitoring and cloud security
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

**[👉 Open Todo App](https://github.com/lakshayagreat/todo-node-aws)**

</details>

## 🧪 More Projects

| Project | What it is | Built with |
|---|---|---|
| 🏎️ [**Velocity**](https://github.com/lakshayagreat/Static-velocity-site) | Website that is checked and deployed on every push. [See it live](https://lakshayagreat.github.io/Static-velocity-site/) | HTML, CSS, GitHub Actions |
| 🌦️ [**Weather App**](https://github.com/lakshayagreat/Django-weather-app) | Weather for any city, with automated tests | Django, Docker, Jenkins |
| 🔐 [**Amplify Todo**](https://github.com/lakshayagreat/amplify-vite-react-template) | Serverless app where users see only their own data | AWS Amplify, Cognito, React |

## 🧰 Toolbox

<p align="center">
  <img src="toolbox.svg" alt="AWS, Terraform, Kubernetes, Docker, GitHub Actions, Jenkins, Linux, Python, PostgreSQL, Git" width="100%">
</p>

<p align="center"><b>Thanks for stopping by! ⭐ If a project helped you, a star is always welcome.</b></p>
