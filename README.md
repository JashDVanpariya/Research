# Automated CI/CD Pipeline 


A Django expense management application for creating, viewing, editing, and deleting expense records. The project includes a custom Python package for calculating the total expense amount and provides Docker, Jenkins, Kubernetes, and AWS Elastic Beanstalk deployment configuration.

## Features

- Add expenses with a name, category, description, amount, and date
- View all expenses in a responsive table
- Edit existing expenses
- Delete expenses with confirmation
- Calculate and display the total expense amount
- Django administration interface

## Tech Stack

- Python 3.9
- Django 4.2.11
- SQLite
- Gunicorn
- Bootstrap 5
- Docker
- Jenkins
- Kubernetes
- AWS EKS
- Google Kubernetes Engine (GKE)

## Project Structure

```text
Research/
├── demoproj/               # Django project settings and WSGI configuration
│   └── library/            # Local expensetrackerlib Python package
├── expense/                # Expense application, models, views, forms, and templates
├── templates/              # Shared base template
├── Dockerfile              # Application container image
├── Jenkinsfile             # EKS and GKE deployment pipeline
├── eks-deployment.yaml     # AWS EKS deployment and LoadBalancer service
├── gke-deployment.yaml     # GKE deployment and LoadBalancer service
├── service.yaml            # Kubernetes expense service
├── requirements.txt        # Python dependencies
└── db.sqlite3              # SQLite database
```

## Local Development

### Prerequisites

- Python 3.9 or newer
- `pip`
- Git

### Setup

```bash
git clone https://github.com/JashDVanpariya/Research.git
cd Research

python -m venv venv
source venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in a browser.

To open the Django administration interface, create an administrator account first:

```bash
python manage.py createsuperuser
```

## Docker

Build and run the application:

```bash
docker build -t expense-tracker .
docker run --rm -p 8000:8000 expense-tracker
```

The container runs the Django WSGI application with Gunicorn on port `8000`.

## Kubernetes

Deploy the provided manifest to a Kubernetes cluster:

```bash
kubectl apply -f eks-deployment.yaml
```

For GKE:

```bash
kubectl apply -f gke-deployment.yaml
```

Both deployment manifests create a LoadBalancer service that exposes the application on port `80`.

## Jenkins

The Jenkins pipeline:

1. Builds through the configured Docker environment.
2. Deploys the application manifest to AWS EKS.
3. Deploys the application manifest to Google GKE.

It expects Jenkins credentials named `AWS_CREDENTIALS` and `GCP_CREDENTIALS`. Cluster names and cloud regions are configured as pipeline environment variables in `Jenkinsfile`.

The included `jenkins-docker/Dockerfile` provides a Jenkins image with Docker, AWS CLI, kubectl, and Google Cloud SDK installed.

## Elastic Beanstalk

The `.ebextensions/django.config` file configures the Elastic Beanstalk Python container to use:

```text
demoproj.wsgi:application
```

## Configuration Notes

The included development settings use SQLite and allow all hosts. Before production deployment, move secrets and environment-specific values out of `demoproj/settings.py`, set `DEBUG = False`, restrict `ALLOWED_HOSTS`, and configure an appropriate production database.
