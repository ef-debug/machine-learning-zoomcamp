# Homework 9: Serverless Deep Learning

Machine Learning Zoomcamp 2026 — DataTalksClub

## Objective

Package a pretrained hair classification model into an AWS Lambda-compatible Docker container and verify reproducible inference across execution environments.

## Implementation

- SHA-256 verification of reference assets.
- ONNX model inspection and CPU inference.
- RGB image preprocessing with bilinear resizing and ImageNet normalization.
- AWS Lambda handler implementation and validation.
- Direct and API Gateway-style invocation testing.
- Docker containerization using AWS Lambda Python 3.13.
- Automated container testing through GitHub Actions.

## Results

| Metric | Result |
|---|---|
| Input dimensions | 1 × 3 × 200 × 200 |
| Output node | output |
| First normalized R value | -1.056 |
| Local inference probability | 0.728 |
| Container inference probability | 0.728 |
| Lambda handler tests | PASS |
| Docker container test | PASS |

## Reproducibility

The official reference model and sample image are downloaded and verified against the provided SHA-256 manifest.

The GitHub Actions workflow automatically downloads the required assets, builds the Docker image, invokes the Lambda container and verifies the prediction.

The workflow can be executed manually from the Actions tab.

## Conclusion

Local ONNX inference and containerized inference produced consistent results, demonstrating a reproducible serverless ML inference pipeline without requiring an AWS account.
