# VProfile

VProfile is a Java Spring MVC application that is packaged as a WAR and deployed on Tomcat. It uses MySQL, Memcached, RabbitMQ, and Elasticsearch.

## Technology stack

- Java 21
- Spring MVC
- Maven
- Apache Tomcat 10
- WAR packaging
- Docker
- Amazon ECR
- Helm
- SonarQube
- GitHub Actions

## Prerequisites

- JDK 21
- Maven 3.9 or later
- Docker
- Access to MySQL, Memcached, RabbitMQ, and Elasticsearch

## Local build

Build and test the application:

```bash
mvn -B verify
```

Generate the WAR file:

```bash
mvn -B clean package
```

The generated WAR is located at `target/vprofile-v2.war`.

Run Checkstyle:

```bash
mvn -B org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle
```

## Configuration

Application service and database settings are in [src/main/resources/application.properties](src/main/resources/application.properties).

The default configuration expects these services:

| Service | Default host | Default port |
|---|---|---|
| MySQL | `vprodb` | `3306` |
| Memcached active host | `vprocache01` | `11211` |
| RabbitMQ | `vpromq01` | `5672` |
| Elasticsearch | `localhost` | `9300` |

Update this file or provide environment-specific configuration before deploying outside the default infrastructure.

## Docker

Build the application image from the repository root:

```bash
docker build \
  --file Docker-files/app/multistage/Dockerfile \
  --tag vprofileappimg:local \
  .
```

Run the container:

```bash
docker run --rm -p 8080:8080 vprofileappimg:local
```

The application is available on port `8080`.

## CI/CD

The pipeline is defined in [ci.yml](.github/workflows/ci.yml).

### Pull requests

A pull request targeting `main` runs:

1. Maven build and unit tests
2. Maven Checkstyle report
3. SonarQube scan
4. SonarQube quality gate check

The pull request merge should remain blocked if the quality gate fails.

Feature branches do not trigger this pipeline because only pushes to `main` and pull requests targeting `main` are configured.

### Pushes to main

A merge or direct push to `main` builds and pushes:

- An ECR image tagged with the commit SHA
- An ECR image tagged `latest`

It then checks out `vprofile-helm` and updates `helm/vprofile/values.yaml` using yq.

The Helm values use this structure:

```yaml
app:
  image:
  tag:
  replicas: 1
  containerPort: 8080
  servicePort: 8080
```

The pipeline passes the ECR registry and commit image tag from the Docker job to the Helm job.

## GitHub configuration

Configure these GitHub Actions secrets:

| Secret | Purpose |
|---|---|
| `SONAR_TOKEN` | Authenticate with self-hosted SonarQube |
| `AWS_ACCESS_KEY_ID` | Authenticate to AWS |
| `AWS_SECRET_ACCESS_KEY` | Authenticate to AWS |
| `HELM_REPO_USER` | Helm repository owner or organization |
| `GITOPS_PAT` | PAT used to push Helm repository changes |

Configure these GitHub Actions variables:

| Variable | Example | Purpose |
|---|---|---|
| `AWS_REGION` | `us-east-1` | AWS region |
| `ECR_REPOSITORY` | `vprofileappimg` | ECR repository name |
| `HELM_REPO_NAME` | `vprofile-helm` | Helm repository name |
| `SONAR_HOST_URL` | `https://sonarqube.example.com` | Self-hosted SonarQube URL |

The SonarQube project settings are read from [sonar-project.properties](sonar-project.properties).
