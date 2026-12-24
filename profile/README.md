# BioMedCloud

BioMedCloud is a web-based cloud computing framework for biomedical image analysis. Users upload a dataset, choose an algorithm and its parameters, and get the results in the browser, without writing code or configuring a computing environment. The algorithms run in Docker containers on AWS Batch, which adds and removes CPU and GPU instances according to the submitted jobs.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`frontend`](https://github.com/BioMedCloud/frontend) | Website, including a 2D/3D viewer of the results |
| [`backend`](https://github.com/BioMedCloud/backend) | API server: accounts, files, parameters and tasks |
| [`lambda-infra`](https://github.com/BioMedCloud/lambda-infra) | AWS Lambda functions that submit and manage jobs, and select their resources |
| [`batch-infra`](https://github.com/BioMedCloud/batch-infra) | AWS Batch compute environments, job queues and job definitions |
| [`batch`](https://github.com/BioMedCloud/batch) | Docker images that run the algorithms on AWS Batch |
| [`algorithms`](https://github.com/BioMedCloud/algorithms) | Image analysis algorithms, one per folder |

A task goes from the website to the backend, then to a Lambda function that submits a job to AWS Batch. The container runs the algorithm and saves the results to Amazon S3.

Two algorithms are integrated. The code of 2D Gaussian localization is in `algorithms`. The code of INSPR Biplane will be added later.

## Deployment order

1. `batch`: copy an algorithm from `algorithms`, build its image, and push it to Amazon ECR.
2. `batch-infra`: deploy the queues and job definitions.
3. `lambda-infra`: deploy the Lambda functions.
4. `backend`: set the environment variables and start the server.
5. `frontend`: build the website and serve it over HTTPS.

The README of each repository has the details.

All repositories are licensed under the Apache License 2.0.
