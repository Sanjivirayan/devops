# Instagram + WhatsApp ECS demo

One GitHub repository, one ECR repository, one ECS cluster, and two ECS services.

## Local test
```bash
docker build -t instagram-web ./instagram
docker run --rm -p 8081:80 instagram-web
# http://localhost:8081

docker build -t whatsapp-web ./whatsapp
docker run --rm -p 8082:80 whatsapp-web
# http://localhost:8082
```

## AWS resources
- One ECR repository: `social-web-apps`
  - Instagram image tag: `instagram-<commit-id>`
  - WhatsApp image tag: `whatsapp-<commit-id>`
- One ECS cluster: `social-apps-cluster`
- Two Fargate task definitions and services:
  - `instagram-task` / `instagram-service`, container name `instagram-container`, port 80
  - `whatsapp-task` / `whatsapp-service`, container name `whatsapp-container`, port 80
- One CodeBuild project with privileged mode enabled and `AWS_DEFAULT_REGION` configured.
- One CodePipeline with GitHub source, one CodeBuild action, and two ECS deploy actions.

The CodeBuild role needs permission to authenticate to ECR and push images to `social-web-apps`. The ECS task execution role needs `AmazonECSTaskExecutionRolePolicy`.

In CodePipeline, add two ECS deploy actions after Build:
1. Instagram action: cluster `social-apps-cluster`, service `instagram-service`, image definitions file `imagedefinitions-instagram.json`.
2. WhatsApp action: cluster `social-apps-cluster`, service `whatsapp-service`, image definitions file `imagedefinitions-whatsapp.json`.

The container names in the task definitions must exactly match the names in the image definitions files.

For a simple public demo, run Fargate tasks in public subnets, enable public IP assignment, and allow inbound TCP port 80 in each service's security group. A production setup should use an Application Load Balancer and HTTPS.
