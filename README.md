# MinIO Exam Project 🚀

Welcome to the MinIO exam!

We will now ask you to configure and implement different stages of an MLOps ecosystem.

The main goal of this project is to orchestrate Docker containers, one for MinIO, one for MLflow, and one for a training pipeline run by DVC, and automate the whole process.

## Prerequisites

* Chapters 1 to 4 of the MinIO module.

* Docker and Docker Compose: writing a `Dockerfile` and a `docker-compose.yaml`.

* The basics of MLflow: tracking server, experiment, run, logging of parameters, metrics and models.

**You do not need to know DVC.** Everything related to DVC is provided in Step 3, ready to copy, and is not assessed. If you want to go further, the DVC module covers this tool in detail, but it is optional for this exam.

**What is assessed:**

* MinIO: server, credentials, persistence, automatic creation of the buckets, connection of the other services.

* MLflow: tracking server whose artifacts are stored in MinIO, and tracking of the training.

* Orchestration and automation with Docker Compose and the `makefile`.

## Getting the project

Start by forking this repository, then clone your fork.

The files to complete are already there, empty or almost empty. These instructions are the same as those of the exam page in the MinIO module.

Now, let's go through the different parts of this project together.


## Project Overview

This project demonstrates the integration of several key tools in the MLOps ecosystem:

* **MinIO**: An open source object storage server compatible with the Amazon S3 cloud storage service. It will be used to store and manage model data and artifacts.

* **DVC**: A tool for versioning data and running pipelines. Here it runs the stages of the project and sends the data files to MinIO. Its configuration is provided.

* **MLflow**: An open source platform for managing the machine learning lifecycle, including experimentation, reproducibility, deployment, and a centralized model registry.

* **Docker**: A platform for building, delivering and running applications in containers. It will be used to containerize each of the services (MinIO, DVC, MLflow).


## Goals

* **Containerization**: Package MinIO, the DVC pipeline, and MLflow into separate Docker containers.

* **Orchestration**: Manage the interaction between these containers.

* **Automation**: Automate the setup and execution of the entire workflow.

* **Data Management and Models**: Use MinIO to store data and model artifacts.

* **ML Lifecycle Management**: Use MLflow to manage the machine learning lifecycle.


## Architecture

```
├── data
│   ├── processed
│   │   ├── X_test.csv
│   │   ├── X_train.csv
│   │   ├── y_test.csv
│   │   └── y_train.csv
│   ├── raw
│   │   ├── data.zip
│   │   └── winequality-red.csv
│   └── status.txt
├── docker
│   ├── minio
│   │   ├── Dockerfile
│   │   └── init_minio.sh
│   ├── mlflow
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── pipeline
│       ├── Dockerfile
│       └── init_dvc.sh
├── logs
│   └── logs.log
├── metrics
│   └── metrics.json
├── models
│   └── model.joblib
├── notebooks
│   └── workflow_steps.ipynb
├── src
│   ├── __init__.py
│   ├── app
│   │   └── app.py
│   └── pipeline
│       ├── __init__.py
│       ├── common_utils.py
│       ├── config.py
│       ├── config.yaml
│       ├── config_manager.py
│       ├── custom_logger.py
│       ├── data_module_def
│       │   ├── __init__.py
│       │   ├── data_ingestion.py
│       │   ├── data_transformation.py
│       │   ├── data_validation.py
│       │   └── schema.yaml
│       ├── entity.py
│       ├── models_module_def
│       │   ├── __init__.py
│       │   ├── model_evaluation.py
│       │   ├── model_trainer.py
│       │   └── params.yaml
│       └── pipeline_steps
│           ├── __init__.py
│           ├── prediction.py
│           ├── stage01_data_ingestion.py
│           ├── stage02_data_validation.py
│           ├── stage03_data_transformation.py
│           ├── stage04_model_trainer.py
│           └── stage05_model_evaluation.py
├── templates
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   └── results.html
├── tests
│   ├── Dockerfile
│   ├── requirements.txt
│   └── tests.py
├── __init__.py
├── .dvcignore
├── .gitignore
├── docker-compose.yaml
├── dvc.lock
├── dvc.yaml
├── makefile
├── README.md
├── requirements.txt
```


## Project Structure

The project will be structured to clearly separate the concerns of each service.

* **docker-compose.yaml**: Defines the services (MinIO, DVC Pipeline, MLflow) and their configurations.

* **makefile**: Defines the various commands needed for building, running, etc. of your project.

In the Docker folder:

* **MinIO folder**: Configuration and setup for the MinIO container.

* **Pipeline folder**: Configuration and setup for the pipeline container (provided in Step 3).

* **MLflow folder**: Configuration and setup for the MLflow container.

**Each folder will be attached to a Docker container, which means they will all have their own Dockerfile and the files they need to work properly!** The pipeline uses the `requirements.txt` at the root of the repository.


# Instructions

## Step 1: Setting up the containerized architecture

This fundamental step involves establishing the basic structure of your project and defining the initial configurations for containerizing each service.

**Instructions:**

1. **Project Structure:** Get to know the directories and files to complete for each component (MinIO, MLflow, pipeline) as well as the main configuration files (`docker-compose.yaml`, `makefile`).

2. **Definition of Docker Services:** In `docker-compose.yaml`, complete the `minio`, `mlflow` and `pipeline` services. Keep these names: they are the addresses used by the tests and by the pipeline. For each service, specify the source of the Docker image (using a local `Dockerfile`).

3. **Creation of Initial Dockerfiles:** Write a `Dockerfile` for MinIO and one for MLflow. The one for the pipeline is provided in Step 3.

    * For MinIO, use the `datascientest/minio:latest` image, as in the rest of the MinIO module. It already contains the `mc` client, so there is nothing to download. The `minio/minio` image is no longer available on Docker Hub, and the `mc` download links on `dl.min.io` no longer work. If you prefer to run `mc` in a separate container, reuse the `Dockerfile.minio-client` from chapter 2 of the module.

    * For MLflow, use version 2.9.2, the one pinned in the `requirements.txt` of the pipeline. The `ghcr.io/mlflow/mlflow:v2.9.2` image works, in the same way as in chapter 4 of the module. If you start from a Python image instead, also install `"sqlalchemy<2.1"`, otherwise the server does not start.

    * Ensure that each `Dockerfile` includes the necessary instructions for installing the specific dependencies of the tool (including those required for interacting with S3-compatible storage).

    * Expose necessary ports for services that provide an interface (MinIO UI/API, MLflow UI).

    * Set a default entry point and/or command for each container.

4. **Python Dependency Management:** List the Python dependencies required by the MLflow service in `docker/mlflow/requirements.txt`, which will be used when building its image.

**Goal of the step:** Have a clear project structure and functional `Dockerfile`s to build the MinIO and MLflow images, thus laying the foundations for orchestration.


## Step 2: MinIO Configuration and Automation

This step focuses on provisioning your MinIO instance and automating the creation of storage resources needed by other services.

**Instructions:**

1. **Configuration of the MinIO Service in `docker-compose.yaml`:**

    * Set access credentials (root user and password) for your MinIO instance via environment variables. The tests connect with the user `minioadmin` and the password `minioadmin`, so use these values here. In a real project, choose your own credentials and never publish them.

    * Map relevant ports from the MinIO container to your local machine to access the S3 API and web UI.

    * Configure a persistent volume to ensure that data stored in MinIO survives the container lifecycle.

2. **Automation of Bucket Creation:** Set up a mechanism so that the storage buckets required by DVC and MLflow are created automatically when the MinIO container starts (or immediately after).

    * This usually involves creating a script (`init_minio.sh`) that uses a MinIO client (like `mc`) to interact with the running MinIO instance.

    * Integrate the execution of this script into the MinIO container startup process, ensuring that it runs after the MinIO server is accessible.

    * In order to align with the tests performed, your buckets must be named `dvc-storage` for the dvc pipeline storage bucket and `mlflow-artifacts` for the mlflow artifacts storage.

## Step 3: Connecting the DVC Pipeline to MinIO (DVC files provided)

The repository contains a small Machine Learning pipeline that is already written. It is run by DVC. You do not need to know DVC: its two files are given below, and your work is to connect them to your MinIO instance.

**What DVC does here:**

* `dvc repro` runs, in order, the stages described in `dvc.yaml`: data ingestion, validation, transformation, model training, then evaluation.

* `dvc push` sends the data files produced by these stages to a remote storage, called a *remote*. Since MinIO is compatible with the S3 API, the remote is simply the address of a bucket (`s3://dvc-storage`) plus the URL of your MinIO server. DVC names each file after its MD5 hash, which is why you will see a `files/md5/` folder in the bucket instead of the original file names.

**Files provided, to copy as they are:**

1. `docker/pipeline/Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir uv && uv pip install --system --no-cache -r requirements.txt

COPY . .

ENV GIT_PYTHON_REFRESH=quiet

CMD ["sh", "docker/pipeline/init_dvc.sh"]
```

2. `docker/pipeline/init_dvc.sh`

```sh
#!/bin/sh
set -e

# 1. Create the DVC project inside the container (no Git repository needed)
dvc init --quiet --no-scm --force

# 2. Use the MinIO bucket dvc-storage as the DVC remote
dvc remote add --force --default minio_storage s3://dvc-storage
dvc remote modify minio_storage endpointurl "$MINIO_ENDPOINT_URL"

# 3. Run the stages described in dvc.yaml (all of them, or only up to the stage given as argument)
dvc repro --force "$@"

# 4. Send the versioned files to MinIO
dvc push --with-deps "$@"
```

The script expects these three environment variables:

| Variable | Expected content |
| --- | --- |
| `MINIO_ENDPOINT_URL` | URL of the S3 API of your MinIO server, as seen from another container |
| `AWS_ACCESS_KEY_ID` | Your MinIO user |
| `AWS_SECRET_ACCESS_KEY` | Your MinIO password |

**Instructions:**

1. **Configuring the `pipeline` service in `docker-compose.yaml`:**

    * Build the image from the Dockerfile above. It copies the whole project, so the build context must be the root of the repository.

    * Give the container the three variables of the table, with the values that match your MinIO service.

    * Set a dependency on the MinIO service. `dvc push` fails if the `dvc-storage` bucket does not exist yet, so the pipeline must start only once the buckets are ready.

2. **Checking the connection:** the training and evaluation stages need MLflow, which you will set up in Step 4. For now, run only the data stages:

```bash
docker-compose build pipeline
docker-compose run --rm pipeline sh docker/pipeline/init_dvc.sh data_transformation
```

The last line must be `6 files pushed`, and the `dvc-storage` bucket must contain a `files/md5/` folder in the MinIO console. If you run the command again, DVC displays `Everything is up to date.` because the files are already in the bucket.

**Step Goal:** Have a `pipeline` service that reaches MinIO with the right address and credentials, and stores its data persistently in the `dvc-storage` bucket.


## Step 4: MLflow integration for experiment tracking

This step involves configuring MLflow to use MinIO as storage for experiment artifacts and integrating MLflow tracking into a training script.

**Instructions:**

1. **Configuration of the MLflow Service in `docker-compose.yaml`:**

    * Set a dependency so that the MLflow container starts after the MinIO container.

    * Map the relevant port from the MLflow container to your local machine to access the web UI.

    * Configure the necessary environment variables so that MLflow can authenticate and connect to your MinIO instance for storing artifacts.

    * Set the MLflow container start command to launch the MLflow tracking server, specifying the location of the tracking database and the artifact path, which should point to the appropriate MinIO bucket.

2. **Connecting the pipeline to MLflow:**

    * Complete the environment of the `pipeline` service. Its scripts find the tracking server through the `MLFLOW_TRACKING_URI` variable.

    * The artifacts do not go through the MLflow server: the pipeline container writes them directly to MinIO. Use chapter 4 of the module to find which variable it is missing.

    * Make sure the pipeline starts only once the MLflow server is ready.

3. **Integration of MLflow Tracking into the Training Script:**

    * Complete `src/pipeline/models_module_def/model_trainer.py`, where the comments `Your code here` are. The evaluation script (`model_evaluation.py`) already logs its own run in the `Default` experiment: keep it as it is.

    * Save the hyperparameters used for training for each run.

    * Log the performance metrics obtained by the model (RMSE, MAE, R2).

    * Save and log the trained model as an MLflow artifact.

    * Run the whole pipeline (`docker-compose run --rm --build pipeline`), then check in the MLflow interface that the `Wine Quality Prediction` experiment contains a run with its parameters, its metrics and its model.

**Step Goal:** Have a working MLflow service that tracks experiments, logs metadata and artifacts in MinIO, integrated into the pipeline.


## Final Step: Orchestration and Full Automation

Once each service is configured and interacting correctly with MinIO, the end goal is to orchestrate everything and automate its execution.

**Instructions:**

1. **Cross-Service Dependencies:** Refine the dependencies between services in the `docker-compose.yaml` to ensure they start in the correct order.

2. **Workflow Automation:** Use the `makefile` to define high-level commands (e.g. `make pipeline`) that will orchestrate the execution of the entire MLOps chain: build the images, start the services and run the pipeline.

3. **Cleanup:** Add commands to the `makefile` to stop and delete Docker containers and volumes.

**Step Goal:** Have a fully functional and automated MLOps ecosystem, where a single command call triggers the execution of the entire pipeline, with the data and models stored in MinIO and the experiments tracked by MLflow.


**We expect a .zip (or .tar) file from you containing the same elements as the previously cloned Git repository, thus keeping the same structure, but with the different steps completed. We should then be able to observe, through the interfaces of the different services (MLflow and MinIO), their proper functioning, in particular the storage of the relevant files (data, model artifacts, etc.) with Minio.**

## Tests

**Your project must also pass the 4 pytest tests accessible via the tests container using the following command:**

```
make tests
```

Run the pipeline before the tests, and leave MinIO and MLflow running.

*The tests performed are as follows:*

1. *Do the `dvc-storage` and `mlflow-artifacts` buckets exist?*

2. *Does MLflow contain at least one experiment?*

3. *Does the `dvc-storage` bucket contain the files sent by the pipeline (`files/md5/`)?*

4. *Does the `mlflow-artifacts` bucket contain the artifacts of the evaluation run (`0/`)?*

**These tests do not check everything.** In particular, they pass even if you have not added the MLflow tracking of the training. Before submitting, also check yourself the persistence of the data, the run of the `Wine Quality Prediction` experiment and your `makefile` commands.


**Good luck!**
