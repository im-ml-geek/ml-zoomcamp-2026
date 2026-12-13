# Homework 10 – Kubernetes

## Objective

Deploy a trained lead-scoring ML model using Docker and Kubernetes, expose the prediction API through a Kubernetes Service, and configure Horizontal Pod Autoscaling (HPA).

## Technologies Used

- Python
- FastAPI
- Docker
- Kubernetes
- kind
- kubectl
- YAML
- Horizontal Pod Autoscaler

## Implementation Steps

1. Build the Docker image using the trained lead-scoring model.
2. Run the Docker container and validate the prediction API.
3. Create a local Kubernetes cluster using kind.
4. Load the Docker image into the Kubernetes cluster.
5. Deploy the ML application using deployment.yaml.
6. Expose the application using service.yaml.
7. Configure port forwarding to access the prediction API.
8. Configure autoscaling using hpa.yaml.

## Key Commands

```bash
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10

kind create cluster --name mlzoomcamp-2026

kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026

kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026

kubectl apply -f service.yaml --context kind-mlzoomcamp-2026

kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026

kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
```

## Homework Answers

| Question | Answer |
|---|---|
| Q1 | 0.770 |
| Q2 | Environment check – kind and kubectl |
| Q3 | Pod |
| Q4 | ClusterIP |
| Q5 | kind load docker-image |
| Q6 | 9696 |
| Q7 | app: subscription |
| Q8 | 3 |

## Confirmed Validation Results

- Docker conversion probability: 0.769799
- Predicted conversion: True
- Kubernetes cluster created successfully
- Application pod status: Running
- Pod readiness: 1/1
- Container restarts: 0
- Kubernetes Service type: ClusterIP
- Port forwarding established successfully

## Troubleshooting

Initially, port forwarding failed because the Kubernetes Service existed without a Deployment or application pods. The issue was resolved by applying the Deployment configuration and verifying pod readiness.

## Key Learnings

I learned how to deploy a trained ML model using Docker and Kubernetes, manage application pods, expose an API through a Kubernetes Service, and configure automatic scaling based on resource utilisation.

This module also helped me understand practical Kubernetes troubleshooting and the importance of validating ML applications across deployment environments.

## Additional Validation

The HPA configuration specifies a minimum of one replica and a maximum of three replicas. Runtime autoscaling and end-to-end Kubernetes prediction consistency are not recorded in these results.

## Reference

DataTalksClub Machine Learning Zoomcamp 2026:
https://github.com/DataTalksClub/machine-learning-zoomcamp
