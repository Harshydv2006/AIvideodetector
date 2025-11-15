# Deployment Guide (Docker & Cloud)

## Local (dev)
- Ensure Docker and docker-compose installed.
- From repository root:
  - docker-compose up --build
- Backend accessible at http://localhost:8000, frontend at http://localhost:3000

## Production (recommendations)
- Containerize backend & frontend.
- Use S3 (or equivalent) to store uploaded videos and artifacts.
- Use PostgreSQL for persistence; Redis for cache & job queue.
- Offload heavy workloads (model inference) to GPU instances or a scalable inference service:
  - Option A: AWS ECS/EKS + EC2 GPU instances
  - Option B: GCP GKE + GPU nodes
  - Option C: Use managed inference endpoints (AWS SageMaker, GCP AI Platform) for heavy models

## Example: Deploy on AWS
1. Push images to ECR.
2. Create RDS PostgreSQL instance.
3. Use ECS Fargate for frontend; ECS with EC2 GPU for backend inference tasks (or use SageMaker endpoints).
4. Use S3 for storage and CloudFront for serving artifacts/heatmaps.
5. Use ALB + ACM for HTTPS.
6. Set up autoscaling and monitoring (CloudWatch).

## Security
- Use HTTPS, enforce API keys / OAuth2, implement RBAC for dashboard users.
- Validate and sandbox uploaded files; run ffmpeg in isolated containers.
- Minimal retention: auto-delete uploaded videos after analysis unless user-consented retention.