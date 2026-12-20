---
title: "Proposal"
date: 2026-12-20T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Deploying a microservices application on Amazon EKS

This is a group project by Cao Cự Giang and Võ Đàm Thành Luân, carried out during the First Cloud AI Journey internship.

### 1. Executive summary

An online store often changes its storefront and product catalog. Developers want to update one service without touching the versions of the others. When the environment is rebuilt, operators have to connect each service to its own database and give it the right permissions.

We propose running the [AWS Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) on Amazon Elastic Kubernetes Service (Amazon EKS). The application has five services. UI renders the storefront, Catalog supplies product details, Carts manages shopping carts, Checkout handles the ordering steps and Orders stores the orders.

The AWS infrastructure is written in Terraform and the five services are declared in Kubernetes manifests. This lets us preview infrastructure changes and deploy each service separately.

### 2. Problem, objectives and scope

#### Why use a common deployment process?

A storefront redesign only needs a UI update. Recreating the MySQL database also means checking the endpoint in the Catalog configuration. If Catalog keeps the old endpoint, the home page can return HTTP 200 while shoppers see no products. The deployment process has to state which component changes and which services to check with it.

#### Objectives and acceptance criteria

| Objective | Approach | Acceptance check |
| --- | --- | --- |
| Rebuild a consistent environment | Manage networking, EKS and data services in Terraform. | Review the deployment plan against the configuration and check the required outputs. |
| Update services independently | Give each microservice its own Deployment and Service. | Update the UI and verify that the other four services retain their current versions. |
| Verify the deployed system | Check Pods, internal connectivity and a sample transaction. | All five Deployments are ready, the UI can reach four APIs and Orders returns the test order ID. |

#### Project scope

We use Terraform to create a VPC, an Amazon EKS cluster and the data services in `us-east-1`. The five Retail Store services run from the published `1.3.0` images on Amazon ECR Public, so building images and CI/CD are out of scope.

Testing covers access through the Application Load Balancer, connections between services and one purchase from product selection to order ID.

### 3. Solution architecture

The Application Load Balancer (ALB) sits in the public subnets. When a shopper opens the store, it forwards the request to the IP address of the UI Pod. The UI and the four services behind it run on Amazon EKS nodes in private subnets. The branches on the right of the diagram show where each service reads and writes data.

[![Retail Store in a VPC spanning three Availability Zones. The ALB routes requests to the UI on EKS. Carts reaches DynamoDB through a gateway endpoint, Catalog uses MySQL, and Checkout uses Redis and calls Orders. Orders writes to PostgreSQL and sends events to SQS.](/images/2-Proposal/retail-store-overview.svg)](/images/2-Proposal/retail-store-overview.svg "Open the full-size architecture diagram")

*When the shopper places an order, Checkout calls Orders. Orders writes the order to PostgreSQL and sends an event to Amazon SQS along the dashed red arrow.*

#### 3.1. Application architecture

Each service has a Deployment that manages its Pods and a Service that keeps a fixed internal address. The UI calls four APIs by Service name. When Kubernetes replaces a Pod, its IP may change but the Service name stays the same.

| Service | Technology | Responsibility and data |
| --- | --- | --- |
| UI | Java, Spring Boot | Renders the store and calls four internal APIs through Kubernetes Services. |
| Catalog | Go, RDS for MySQL | Looks up products in the `catalogdb` database. |
| Carts | Java, Spring Boot, DynamoDB | Updates quantities in the `Items` table and retrieves a shopper's cart by customer ID. |
| Checkout | Node.js, NestJS, ElastiCache for Redis OSS | Keeps session data as the shopper moves between delivery and confirmation screens. |
| Orders | Java, Spring Boot, RDS for PostgreSQL, Amazon SQS | Saves orders in `ordersdb`, supports order lookup and publishes events for further processing. |

Take Catalog as an example. To update it, we change the image version in its Deployment and watch the new Pod. The UI still calls `http://catalog`. Once the Pod is ready, we reload the product list to see that the MySQL connection still works.

#### 3.2. AWS infrastructure and request flow

The VPC spans three Availability Zones in Northern Virginia. The pilot uses one On-Demand EC2 instance and three Spot instances. Both RDS databases run in Single-AZ mode.

1. The browser sends HTTP requests to the ALB on port 80. The AWS Load Balancer Controller reads the Ingress and sets up the ALB to forward them straight to the UI Pod IP on port 8080.
2. The UI gets product details from Catalog. When the shopper adds an item, Carts writes to DynamoDB through a VPC gateway endpoint.
3. Checkout keeps the session in Redis while the shopper goes through delivery and simulated payment.
4. When the order is placed, Checkout calls Orders. Orders writes it to PostgreSQL and sends an event to Amazon SQS. The UI shows the order ID.
5. An operator uses that ID to check the Orders API, then looks at the cart and the queue again.

The nodes share one NAT gateway in `us-east-1a` to call public APIs such as SQS and Secrets Manager. Same-region traffic to DynamoDB and S3 goes through two gateway endpoints and skips the NAT. If the NAT fails, sending events or fetching new credentials may be interrupted.

#### 3.3. Permissions and data protection

EKS Pod Identity links each ServiceAccount that calls AWS to an IAM role. Carts can work with the cart table. Catalog and Orders can read the database credentials, and Orders can also send messages to SQS.

Terraform uses `password_wo` when creating the RDS instances, so the password is not kept in state. At Pod startup, the AWS Secrets and Configuration Provider (ASCP) and the Secrets Store CSI Driver read one secret shared by the pilot environment and sync it to `catalog-db` and `orders-db`.

The security group of each data store only accepts connections from the EKS security group: port 3306 for MySQL, 5432 for PostgreSQL and 6379 for Redis.

### 4. Implementation plan

The Terraform code is split into four parts: state storage, the VPC, the EKS cluster and the data services. Each part has its own state file in Amazon S3. We read `terraform plan` before every apply.

The EKS cluster has two EC2 node groups in private subnets. The AWS Load Balancer Controller manages the ALB from the Ingress. The Pod Identity Agent and the Secrets Store CSI Driver give the application its permissions and credentials.

For the application, we compare the database endpoints with the Terraform outputs, edit the ConfigMaps and apply the manifests with `kubectl`. Each service has its own manifests and can be updated separately.

After deployment we check the Deployments, the ALB targets and the connections to the data services. The steps to build the environment, run a test purchase and clean up are written down in the [Workshop](../5-workshop/).

### 5. Timeline and milestones

| Period | Phase | Deliverable |
| --- | --- | --- |
| 1 Oct - 1 Nov 2026 | Preparation | Define AWS access, network boundaries and state storage. |
| 2 Nov - 6 Dec | Design | Map connections, access permissions and storage requirements for the five services. |
| 7-13 Dec | Infrastructure | Set up S3, the VPC and the application subnets. |
| 14-19 Dec | Integration | Provision EKS, connect data services and deploy the UI. |
| 20 Dec | Evaluation | Check all five Deployments, verify ALB connectivity and place a test order. |

### 6. Estimated budget

We only open the environment while testing. The table compares a four-hour session with 730 hours of continuous running in `us-east-1`. These are estimates for the pilot configuration, not an actual bill.

| Component | Sizing assumption | 4 hours (USD) | 730 hours (USD) |
| --- | --- | ---: | ---: |
| EKS | One cluster under standard version support | 0.40 | 73.00 |
| EC2 | One On-Demand `t3.small` and three Spot instances | 0.20 | 37.08 |
| EBS | Four 20 GiB root volumes, assumed gp3 | 0.04 | 6.40 |
| RDS | MySQL `db.t3.micro` and PostgreSQL `db.t4g.micro`, each Single-AZ with 20 GiB gp3 | 0.16 | 28.69 |
| ElastiCache | One Redis OSS `cache.t3.micro` node | 0.07 | 12.41 |
| ALB | One ALB averaging 0.1 LCU | 0.09 | 17.01 |
| NAT gateway | One gateway processing 1 GB and 20 GB respectively | 0.23 | 33.75 |
| Public IPv4 | Three ALB addresses and one NAT address assumed | 0.08 | 14.60 |
| S3, DynamoDB, SQS, Secrets Manager | One secret, 0.1 GB each in S3 and DynamoDB, plus request charges | < 0.01 | 0.53 |
| **Estimated total** | **Rounded after summing** | **1.27** | **223.48** |

EKS and the NAT gateway make up about 48% of the 730-hour estimate, and scaling down EC2 does not reduce either of them. Once we have saved the evidence and chosen which data to keep, we remove resources in dependency order.

The assumed [Spot price](https://aws.amazon.com/ec2/spot/pricing/) is USD 0.010 per instance-hour. If it rises by USD 0.005, three instances over 730 hours cost USD 10.95 more. The estimate leaves out taxes, discounts, surplus CPU credits, cross-AZ transfer, outbound internet traffic and retained snapshots.

### 7. Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Stale configuration after recreating EKS or RDS | Tools may target the wrong cluster or services may lose database access. | Update kubeconfig, verify Pod Identity associations and compare ConfigMaps with Terraform outputs. |
| Spot interruption when the cluster has no spare Pod capacity | Each service has one replica. Its replacement may have to wait. | Reserve capacity, increase replicas and test node replacement before increasing traffic. |
| Failure of a Single-AZ RDS instance or the only Redis node | Shoppers could lose their session or temporarily lose access to order history. | Test RDS recovery from a backup. Evaluate RDS Multi-AZ and Redis replicas. |
| Public HTTP and shared credentials | The test configuration could expose real customer data. | Use synthetic data only. Add HTTPS and separate database accounts and secrets before launch. |

### 8. Results and next steps

On 20 December 2026 we ran the five microservices on Amazon EKS with one On-Demand EC2 instance and three Spot instances, then placed a test order to check that the services worked together.

| Check | Observed result |
| --- | --- |
| Application readiness | All five Deployments had 1/1 Pods ready. The cluster reached its limit of 35 Pods, with 30 system Pods and 5 application Pods. |
| Access through the ALB | The home page returned HTTP 200. The `/topology` page showed that the UI reached all four internal APIs. |
| Data integration | The team accessed the UI through `kubectl port-forward` and added one item. DynamoDB and the Redis checkout session both recorded a quantity of one. The Orders API returned exactly one order matching the confirmation ID. |
| Event publication | The approximate number of available SQS messages increased from zero to one. The team did not inspect the message body. |

We have not yet rebuilt the whole environment from code, and we have not tried updating the UI on its own. Both need spare room in the cluster for new Pods. Next time we will repeat the purchase through the ALB while updating the UI, watch for HTTP errors and check the versions of the other four services.

### Project team

| Full name | Email |
| --- | --- |
| Võ Đàm Thành Luân | thanhluanvodam7@gmail.com |
| Cao Cự Giang | tigiang2004@gmail.com |
