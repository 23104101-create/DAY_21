# Day 21 – Set 1: Retail Application Deployment on Cloud

**Selected set:** Set 1 – Retail Application Deployment on Cloud  
**Stack:** Java 21, Spring Boot, Maven, MySQL 8.4, Docker Compose

## 1. Deployment architecture (AWS)

```text
Customers / Web or Mobile
          |
          v
Amazon Route 53 (DNS)
          |
          v
Application Load Balancer (public subnets, multiple AZs)
          |
          v
Amazon ECS on AWS Fargate (private subnets)
  Spring Boot application containers
  Auto Scaling: scale tasks based on CPU / request count
          |
          v
Amazon RDS for MySQL 8.4 (private DB subnets, Multi-AZ)
          |
          +----> Amazon S3 (product images / exports / backups)

Amazon CloudWatch: logs, metrics, alarms and dashboards
AWS Secrets Manager: database credentials
```

For the stated peak of 5,000 concurrent users, deploy multiple application tasks across at least two Availability Zones, place the database in private subnets, enable connection pooling, and load-test before choosing task counts and database capacity. The number of tasks/DB instance size cannot be determined from concurrency alone.

## 2. AWS and Azure service comparison

| Component | AWS | Azure |
|---|---|---|
| DNS | Amazon Route 53 | Azure DNS |
| Load balancer / HTTP entry | Application Load Balancer | Azure Application Gateway |
| Container application hosting | Amazon ECS with AWS Fargate | Azure Container Apps |
| Managed MySQL | Amazon RDS for MySQL | Azure Database for MySQL – Flexible Server |
| Object storage | Amazon S3 | Azure Blob Storage |
| Monitoring and logs | Amazon CloudWatch | Azure Monitor + Log Analytics |
| Secrets | AWS Secrets Manager | Azure Key Vault |
| Private network | Amazon VPC | Azure Virtual Network |

## 3. Service models and justification

| Component | Model | Reason |
|---|---|---|
| DNS, load balancer | PaaS / managed service | Cloud provider operates the underlying infrastructure; we configure routing and rules. |
| ECS Fargate / Azure Container Apps | PaaS (container platform) | We provide the container image while the provider manages the host infrastructure. |
| RDS MySQL / Azure Database for MySQL | PaaS (DBaaS) | Provider manages database infrastructure, patching options, backups and availability features; we manage schema and data. |
| S3 / Blob Storage | PaaS (object storage) | Provider operates durable storage; application manages objects and access policies. |
| CloudWatch / Azure Monitor | PaaS | Managed monitoring and logging platform. |
| Secrets Manager / Key Vault | PaaS | Managed secure storage and access to secrets. |

The overall solution is primarily **PaaS**, with managed cloud services. It is not SaaS because the retailer is deploying and operating its own application.

## 4. Dockerfile

The `Dockerfile` in this project uses a multi-stage build:
- Build stage uses Maven and JDK 21 to compile/package the application.
- Runtime stage contains only the Java 21 JRE and packaged JAR.
- The runtime process runs as the non-root `spring` user.

## 5. Run locally with Docker Compose

### Requirements
- Docker Desktop or Docker Engine with the Compose plugin
- Internet access for the first image/dependency downloads

From this project directory, run:

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Wait until the app starts, then verify the health endpoint:

```bash
curl http://localhost:8080/actuator/health
```

Expected health response:

```json
{"status":"UP"}
```

Create a test order:

```bash
curl -X POST http://localhost:8080/api/orders \
  -H "Content-Type: application/json" \
  -d '{"customerName":"Naveen","productName":"Laptop","quantity":2,"unitPrice":45000.00}'
```

List saved orders:

```bash
curl http://localhost:8080/api/orders
```

The response should include the saved order. The app connects to MySQL using the Compose service hostname `mysql`, not `localhost`.

Stop the containers:

```bash
docker compose down
```

Remove containers and the database volume (this deletes local database data):

```bash
docker compose down -v
```

## 6. Run evidence

I have included reproducible verification commands above. Run them on a machine with Docker to capture actual output for submission. No Docker execution result is claimed by this source package.

## Project structure

```text
Day21_Set1_Retail_Cloud_Deployment/
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── pom.xml
├── README.md
└── src/
    └── main/
        ├── java/com/naveen/retail/
        │   ├── RetailOrderApplication.java
        │   └── order/
        │       ├── CreateOrderRequest.java
        │       ├── Order.java
        │       ├── OrderController.java
        │       ├── OrderNotFoundException.java
        │       └── OrderRepository.java
        └── resources/application.yml
```

**Security note:** The credentials in `docker-compose.yml` are demonstration-only local credentials. For a real cloud deployment, use Secrets Manager or Key Vault, private networking, TLS, least-privilege IAM/RBAC, and managed database encryption. Do not commit production secrets.
