# Homework 10: Kubernetes and Model Serving

Machine Learning Zoomcamp 2026 — DataTalksClub

## Objective

Deploy a pretrained lead-scoring API to Kubernetes using kind and verify consistent inference across Docker and Kubernetes environments.

## Implementation

- Official 2026 reference model and deployment artifacts.
- Docker image build and local API inference.
- Kubernetes cluster creation using kind.
- Local Docker image loading into the cluster.
- Deployment configuration and readiness validation.
- ClusterIP service and port forwarding.
- Horizontal Pod Autoscaler configuration.
- Automated deployment and testing through GitHub Actions.

## Environment

| Component | Configuration |
|---|---|
| kind | 0.33.0 |
| kubectl | v1.37.0 |
| Cluster | mlzoomcamp-2026 |
| Docker image | zoomcamp-model:2026-hw10 |
| Container port | 9696 |
| Service type | ClusterIP |
| Service selector | app: subscription |
| HPA replica range | 1–3 |
| Target CPU utilization | 20% |

## Results

| Metric | Result |
|---|---|
| Local inference probability | 0.770 |
| Kubernetes inference probability | 0.770 |
| Absolute difference | 0.00000000 |
| Inference comparison | PASS |
| Kubernetes deployment | PASS |
| HPA configuration | PASS |

Live autoscaling was not evaluated because metrics-server was not configured.

## Reproducibility

The GitHub Actions workflow uses the official reference commit `9e53195575c1e350e4137e9df093eb77899a5b2d`.

It automatically builds the Docker image, creates the Kubernetes cluster, loads the image, deploys the API, compares predictions, configures the HPA and cleans up the cluster.

The workflow can be executed manually from the Actions tab.

## Conclusion

The lead-scoring API was successfully deployed to Kubernetes. Identical predictions across Docker and Kubernetes confirmed consistent and reproducible model serving.
