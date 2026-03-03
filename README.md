# MLOps Project – AWS

A full **end-to-end MLOps pipeline template** designed for automating ML workflows in the cloud. This project provides a reusable framework to implement ML pipelines with **experiment tracking, reproducibility, containerization, and cloud deployment**.

It is focused on **AWS**, but most components use API-based services and can be adapted to other cloud providers.

## Introduction

As ML adoption grows, challenges arise in managing **experiments, models, and data**:

* Which model performed best and why?
* Which dataset was used for a particular experiment?
* How do we reproduce results from previous runs?
* Where are models stored and tracked?

**MLOps (Machine Learning Operations)** addresses these issues by applying **DevOps principles** to ML workflows.

This template demonstrates how to build a **reproducible ML pipeline** in a cloud environment using:

* **MLFlow** – model tracking and registry
* **DVC** – data versioning (optional, integrated with MLFlow)
* **Docker** – containerization for environment reproducibility
* **AWS S3 / ECR** – cloud storage and container registry
* **Apache Airflow** – job scheduling for automated pipelines

---

## Project Objectives

1. Standardize project structure for collaboration across teams.
2. Build a **reproducible ML pipeline** with MLFlow.
3. Version training data to ensure model reproducibility.
4. Containerize pipelines using Docker for cross-OS compatibility.
5. Schedule pipelines on cloud resources to leverage scalability and computational power.

---

## Project Structure

```
root/
├── data/          # Sample/test data (primarily from S3)
├── notebooks/     # Analysis and exploration notebooks
├── src/           # Source code for ML pipeline
│   ├── data/      # Data ingestion & cleaning modules
│   ├── features/  # Feature engineering modules
│   ├── models/    # Model training & inference modules
│   ├── lib/       # Utility/helper functions
│   └── examples/  # Usage examples & documentation
├── Dockerfile
├── MLProject      # MLFlow pipeline definition
├── main.py        # Entry point for pipeline execution
├── conda.yaml     # Environment specification
├── requirements.txt
└── README.md
```

---

## Environment Setup

1. Install AWS CLI v2 and export credentials:

```bash
aws configure
```

2. Create conda environment:

```bash
conda env create -f conda.yaml
conda activate mlops_aws
```

3. Install MLFlow:

```bash
pip install mlflow
conda install -c conda-forge mlflow
```

4. Run MLFlow UI:

```bash
mlflow ui
```

Access: [http://localhost:5000](http://localhost:5000)

---

## ML Pipeline

* Built using **MLFlow**, which manages:

  * Experiment tracking
  * Parameter logging (`mlflow.log_param`)
  * Metrics logging (`mlflow.log_metric`)
  * Model registry (`mlflow.sklearn.log_model`)

* Pipeline entry points are defined in `MLProject` with **steps and environments**:

  * `local` – run on local machine
  * `dev` – run on AWS dev account
  * `prod` – run on AWS production account

### Run Full Pipeline

```bash
python main.py
```

### Run Individual Steps

```bash
python main.py --step "make_data"
python main.py --step "feat_data"
python main.py --step "train_model"
python main.py --step "predict"
```

### Set Environment

```bash
python main.py --step "train_model" --environment "dev"
```

---

## Data Versioning

* **DVC** is optional if MLFlow is used for experiment tracking.
* Benefits: track training data, enable reproducibility, compare models across datasets.
* Example usage: save training dataset to S3 and log hash for reproducibility.

---

## Containerization

* **Docker** ensures OS-independent reproducibility.
* Use a **lightweight Conda-based Alpine image** for all dependencies.
* Build and run locally:

```bash
./build_docker.sh
./run_docker.sh
```

* Run with AWS credentials for cloud pipelines:

```bash
./run_docker_cloud.sh
```

* Container images can be stored in **AWS ECR** and deployed to cloud job schedulers.

---

## Scheduler: Apache Airflow

* Each pipeline step can run as an Airflow DAG task.
* Benefits: scalable execution using cloud resources, EC2 instances, or GPUs.
* Example DAG tasks can be customized for computational requirements at each pipeline stage.

---