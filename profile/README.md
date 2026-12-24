# BioMedCloud

BioMedCloud is a web-based cloud computing framework for biomedical image analysis. Users upload a dataset, choose an algorithm and its parameters, and get the results in the browser, without writing code or configuring a computing environment. The algorithms run in Docker containers on AWS Batch, which adds and removes CPU and GPU instances according to the submitted jobs.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`BioMedCloud-frontend`](https://github.com/BioMedCloud/BioMedCloud-frontend) | Website, including a 2D/3D viewer of the results |
| [`BioMedCloud-backend`](https://github.com/BioMedCloud/BioMedCloud-backend) | API server: accounts, files, parameters and tasks |
| [`BioMedCloud-lambda-infra`](https://github.com/BioMedCloud/BioMedCloud-lambda-infra) | AWS Lambda functions that submit and manage jobs, and select their resources |
| [`BioMedCloud-batch-infra`](https://github.com/BioMedCloud/BioMedCloud-batch-infra) | AWS Batch compute environments, job queues and job definitions |
| [`BioMedCloud-batch`](https://github.com/BioMedCloud/BioMedCloud-batch) | Docker images that run the algorithms on AWS Batch |

A task goes from the website to the backend, then to a Lambda function that submits a job to AWS Batch. The container runs the algorithm and saves the results to Amazon S3.

The code of the two integrated algorithms, 2D Gaussian localization and INSPR Biplane, will be added later.

## Deployment order

1. `BioMedCloud-batch`: build the images and push them to Amazon ECR.
2. `BioMedCloud-batch-infra`: deploy the queues and job definitions.
3. `BioMedCloud-lambda-infra`: deploy the Lambda functions.
4. `BioMedCloud-backend`: set the environment variables and start the server.
5. `BioMedCloud-frontend`: build the website and serve it over HTTPS.

The README of each repository has the details.

All repositories are licensed under the Apache License 2.0.
