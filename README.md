# Lithuania Weather Data Pipeline

A containerised ETL (Extract, Transform, Load) pipeline that collects weather observations from the Lithuanian Hydrometeorological Service (LHMT) API, processes and validates the data using Python and Pandas, and stores the results in an SQLite database.

The project demonstrates fundamental data engineering concepts, including API data extraction, data transformation, data quality validation, database loading, automated testing, Docker containerisation, and Continuous Integration (CI) with GitHub Actions.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Technology Stack](#technology-stack)
4. [Pipeline Architecture](#pipeline-architecture)
5. [How the Pipeline Works](#how-the-pipeline-works)
6. [Data Quality Checks](#data-quality-checks)
7. [Database Design](#database-design)
8. [Project Structure](#project-structure)
9. [Local Installation and Setup](#local-installation-and-setup)
10. [Running the Pipeline](#running-the-pipeline)
11. [Running Automated Tests](#running-automated-tests)
12. [Docker Implementation](#docker-implementation)
13. [Docker Compose and Data Persistence](#docker-compose-and-data-persistence)
14. [Continuous Integration with GitHub Actions](#continuous-integration-with-github-actions)
15. [Future Improvements](#future-improvements)
16. [Author](#author)

---

## 1. Project Overview

This project implements an automated weather data pipeline using weather observations provided by the Lithuanian Hydrometeorological Service (LHMT).

The pipeline retrieves weather observations from five Lithuanian weather stations through the LHMT API. The collected data is processed using Python and Pandas to ensure consistency and quality before being stored in an SQLite database.

The project follows the ETL process:

- **Extract:** Retrieve weather observations from the LHMT API.
- **Transform:** Clean, convert, and validate the collected data.
- **Load:** Store the processed observations in an SQLite database.

The pipeline is designed to support repeated execution while preventing duplicate database records.

The project also includes Docker containerisation and GitHub Actions to make execution and automated testing more consistent.

## 2. Project Objectives

The main objectives are:

- Retrieve weather observations from the LHMT API.
- Collect data from five Lithuanian weather stations.
- Process and clean the collected data using Pandas.
- Convert observation timestamps into a consistent format.
- Implement data quality checks to identify invalid records.
- Store processed weather observations in SQLite.
- Prevent duplicate records when the pipeline runs repeatedly.
- Containerise the application using Docker.
- Use Docker Compose to simplify execution and persist database data.
- Automate Docker image building and test execution using GitHub Actions.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Main programming language |
| LHMT API | Weather data source |
| Pandas | Data manipulation and transformation |
| SQLite | Relational database for storing observations |
| Pytest | Automated testing |
| Docker | Application containerisation |
| Docker Compose | Container execution and volume management |
| Git and GitHub | Version control and project hosting |
| GitHub Actions | Continuous Integration (CI) |

## 4. Pipeline Architecture

The project follows a simple ETL architecture.

```text
        LHMT Weather API
                |
                v
       Extract Weather Data
                |
                v
       Transform with Pandas
                |
                v
        Data Cleaning
                |
                v
       Data Quality Validation
                |
                v
         SQLite Database
                |
                v
       Stored Observations
```

The application is packaged into a Docker image. Docker Compose runs the container and connects a persistent volume to the database directory.

GitHub Actions automatically builds the Docker image and executes the automated tests when changes are pushed to the main branch or when a pull request targets main.

## 5. How the Pipeline Works

### 5.1 Data Extraction

The pipeline retrieves weather observations from the LHMT API:

API base URL:

`https://api.meteo.lt/`

The application requests the latest available observations for five configured weather stations.

The retrieved data contains weather-related information such as station identification, observation time, temperature, humidity, and wind speed.

### 5.2 Data Transformation

Pandas is used to convert the collected information into a structured DataFrame.

The transformation process includes:

- Converting observation timestamps into a consistent datetime format.
- Removing duplicate observations based on station and observation time.
- Preparing the data for validation and database insertion.
- Ensuring that the data has the expected structure.

### 5.3 Data Validation

Before loading the data into the database, the pipeline performs quality checks.

These checks help identify invalid or incomplete weather observations.

The pipeline stops processing when the validation rules are not satisfied.

### 5.4 Data Loading

After successful validation, the processed observations are loaded into an SQLite database.

The database uses a composite primary key to identify each observation uniquely:

- `station_code`
- `observation_time_utc`

The pipeline uses SQLite's `INSERT OR REPLACE` operation to avoid creating duplicate records for the same station and observation timestamp.

## 6. Data Quality Checks

Data quality is an important part of the pipeline.

The following checks are implemented:

| Check | Description |
|---|---|
| Empty DataFrame | Ensures that the pipeline does not process empty data. |
| Temperature validation | Checks whether temperature values are within the accepted range. |
| Humidity validation | Checks whether humidity values are within the accepted range. |
| Wind speed validation | Ensures wind speed is not negative. |
| Duplicate validation | Checks for duplicate observations. |
| Timestamp conversion | Ensures observation times are converted into a consistent format. |

These checks help prevent invalid weather observations from being stored in the database.

## 7. Database Design

The project uses SQLite to store processed weather observations.

The main database table is:

`observations`

Each record represents a weather observation from a particular station at a particular time.

The table uses a composite primary key:

`PRIMARY KEY (station_code, observation_time_utc)`

This combination ensures that the same station cannot have multiple records with the same observation timestamp.

### Duplicate Prevention

The pipeline uses:

`INSERT OR REPLACE`

This makes repeated loading idempotent for a given station and observation timestamp.

In other words, running the same data through the loading process again does not create additional records with the same composite key.

The pipeline can accumulate observations across repeated runs as new observation timestamps become available from the API. However, the latest-observations endpoint does not itself provide a complete historical archive.

## 8. Project Structure

The project is organised as follows:

```text
meteo-pipeline/
│
├── .github/
│   └── workflows/
│       └── docker-ci.yml
│
├── tests/
│   └── test_pipeline.py
│
├── pipeline.py
│
├── requirements.txt
│
├── Dockerfile
│
├── docker-compose.yml
│
├── .dockerignore
│
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `pipeline.py` | Contains the ETL pipeline implementation. |
| `requirements.txt` | Lists the Python dependencies. |
| `tests/test_pipeline.py` | Contains automated tests for pipeline functionality. |
| `Dockerfile` | Defines how the application Docker image is built. |
| `docker-compose.yml` | Defines the application service and persistent database volume. |
| `.dockerignore` | Excludes unnecessary files from the Docker build context. |
| `.github/workflows/docker-ci.yml` | Defines the GitHub Actions CI workflow. |

## 9. Local Installation and Setup

### Prerequisites

Install the following:

- Python 3.12 or later.
- Git.
- Docker Desktop (required for container execution).

### Clone the Repository

```bash
git clone https://github.com/Fahikader/lithuania-weather-pipeline.git
```

Navigate into the project directory:

```bash
cd lithuania-weather-pipeline
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## 10. Running the Pipeline

To execute the pipeline locally:

```bash
python pipeline.py
```

The pipeline retrieves weather observations, transforms the data, performs validation, and stores the results in SQLite.

The default database location is `weather.db`.

The database path can also be configured using the `DB_PATH` environment variable.

For example, in PowerShell:

```powershell
$env:DB_PATH = "weather.db"
python pipeline.py
```

## 11. Running Automated Tests

The project uses Pytest to verify important pipeline functionality.

Run all tests locally:

```bash
python -m pytest -v
```

The automated tests cover:

1. Timestamp conversion and duplicate removal.
2. Successful validation of correct data.
3. Rejection of invalid temperature values.
4. Rejection of invalid humidity values.
5. Rejection of negative wind speed.
6. Rejection of empty datasets.
7. Idempotent database loading.

The tests help ensure that the pipeline processes data correctly and that database loading behaves as expected.

## 12. Docker Implementation

Docker is used to package the application and its dependencies into a container.

This makes the pipeline easier to run in different environments without manually installing the Python dependencies each time.

### Dockerfile

The Dockerfile defines the application environment.

The main steps are:

1. Use the official Python 3.12 slim image as the base image.
2. Set `/app` as the working directory.
3. Copy the requirements file.
4. Install the Python dependencies.
5. Copy the project files into the container.
6. Create the `/data` directory.
7. Configure the database path as `/data/weather.db`.
8. Execute `pipeline.py` when the container starts.

### Build the Docker Image

```bash
docker compose build
```

Alternatively:

```bash
docker build -t weather-pipeline .
```

### Run the Pipeline with Docker Compose

```bash
docker compose up
```

The container executes the pipeline and exits after completing the ETL process.

An exit code of `0` indicates successful execution.

### Run Tests Inside Docker

```bash
docker compose run --rm --entrypoint python weather-pipeline -m pytest -v
```

This command executes the automated tests inside the Docker container rather than relying on the local Python environment.

## 13. Docker Compose and Data Persistence

Docker Compose simplifies the management of the application container.

The project uses a named Docker volume:

`weather-data`

This volume is mounted at:

`/data`

The SQLite database is stored at:

`/data/weather.db`

### Why Use a Docker Volume?

Containers are temporary environments. Data stored only inside a container can disappear when the container is removed.

A Docker volume provides persistent storage outside the container's writable filesystem.

Therefore, the SQLite database remains available when the application container is recreated, as long as the named volume is retained.

### Useful Docker Commands

Check running containers:

```bash
docker ps
```

List Docker images:

```bash
docker images
```

List Docker volumes:

```bash
docker volume ls
```

Stop and remove Compose containers:

```bash
docker compose down
```

The named database volume is retained when using this command.

To remove the volume as well:

```bash
docker compose down -v
```

**Warning:** The last command deletes the project's persistent database volume and its stored data.

## 14. Continuous Integration with GitHub Actions

GitHub Actions is used to automate the Docker build and testing process.

The workflow is located at:

`.github/workflows/docker-ci.yml`

### When Does the Workflow Run?

The workflow is triggered when:

- Code is pushed to the `main` branch.
- A pull request targets the `main` branch.

### CI Workflow Steps

The workflow performs the following operations:

**1. Checkout repository**

Downloads the repository into the GitHub Actions runner.

**2. Set up Docker Buildx**

Prepares the Docker build environment.

**3. Build Docker image**

Builds the project image using the Dockerfile.

**4. Run automated tests**

Starts a container from the built image and executes:

```bash
python -m pytest -v
```

### Why Is CI Useful?

Without CI, developers need to remember to build the Docker image and run tests manually after making changes.

With GitHub Actions, these steps run automatically whenever the configured Git events occur.

This helps identify problems earlier and improves the reliability of code changes.

### Checking Workflow Results

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select the latest Docker CI workflow run.
4. Check the build and test steps.
5. Confirm that the workflow completes successfully.

A successful workflow indicates that the Docker image was built and the automated tests passed in the GitHub Actions environment.

## 15. Future Improvements

Possible future improvements include:

- Introduce Apache Airflow to schedule and orchestrate regular pipeline execution.
- Use PostgreSQL as an alternative database for a larger data environment.
- Add more comprehensive data quality checks.
- Implement structured logging and error handling.
- Add monitoring and notifications for pipeline failures.
- Store historical weather observations through scheduled collection.
- Extend the pipeline to collect data from additional weather stations.
- Introduce a cloud storage solution for scalable data storage.

## 16. Author

**Project:** Lithuania Weather Data Pipeline

**Author:** Fahima Abdul Kader

**GitHub:** [Fahikader](https://github.com/Fahikader)

**Repository:** [Lithuania Weather Data Pipeline](https://github.com/Fahikader/lithuania-weather-pipeline)

---

*This project was developed as a practical demonstration of Python-based ETL development, data quality validation, SQL database loading, Docker containerisation, automated testing, and Continuous Integration.*
