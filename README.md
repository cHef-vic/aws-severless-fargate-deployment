# aws-severless-fargate-deployment

## 1. The Problem: The Operational Burden of Traditional Hosting

For businesses looking to host a web application, traditional server-based architectures present significant headaches:

*   **Server Management:** teams spend countless hours patching operating systems, updating web servers, and managing security vulnerabilities.
*   **The "Works on My Machine" Problem:** code that runs perfectly on a developer's laptop often breaks in production due to missing dependencies or differing OS versions.
*   **Wasted Costs:** companies pay for servers 24/7, even during periods of zero traffic, leading to wasted IT budgets.
*   **Single Points of Failure:** relying on a single server means that if it crashes, the application goes offline.

## 2. The Solution

This project solves these operational burdens by deploying a web application using a serverless container architecture. By packaging the application into a Docker container and running it on **Amazon ECS with AWS Fargate**, I achieved:

*   **Consistency:** the container included the OS, the web server, and the code, guaranteeing the app runs identically everywhere.
*   **Zero Server Management:** with Fargate, there are no underlying EC2 servers to patch, provision, or SSH into. AWS handles all infrastructure management.
*   **High Availability:** the architecture ran multiple container instances behind a Load Balancer, ensuring zero downtime if a container failed.
*   **Cost Efficiency:** you only pay for the exact vCPU and memory your containers consume, down to the second.

  ## 3. Architecture & Application Flow

[Architecture Diagram](architecture-diagram.png)

**The Deployment Journey:**
1.  **Local Development:** The application (index.html) and its environment were defined using a Dockerfile.
2.  **Build:** Docker Desktop built the Dockerfile into a portable container image.
3.  **Amazon ECR (Elastic Container Registry):** The image was pushed to a private AWS registry, acting as a secure storage hub for the container.
4.  **Amazon ECS (Elastic Container Service):** ECS then orchestrates the deployment. It pulls the image from ECR and runs it on **AWS Fargate**, which provides the serverless compute environment.
5.  **Application Load Balancer (ALB):** Sits in public subnets and acts as the public front door, distributing incoming internet traffic evenly across healthy containers.

## 4. AWS Services Used

| Service | Function in this Project |
| :--- | :--- |
| **Docker** | Packages the application and its dependencies into a single, portable image. |
| **Amazon ECR** | A fully managed Docker container registry used to store and secure the application images. |
| **Amazon ECS** | The container orchestration service that manages the state and scaling of the application. |
| **AWS Fargate** | The serverless compute engine for containers. It removes the need to manage underlying EC2 servers. |
| **Application Load Balancer** | Distributes incoming HTTP traffic across multiple container targets to ensure high availability. |
| **Amazon VPC** | Provides the isolated network environment, including public subnets for the ALB and routing to the internet. |

## 5. High Availability & Networking

*   **Desired Tasks = 2:** The ECS Service was configured to run two copies of the container simultaneously, so if one crashes or is deemed unhealthy, the Service immediately provisions a replacement.
*   **Load Balancing:** The ALB routes traffic only to healthy containers and users are never exposed to a dead server.
*   **Security Boundaries:** 
    *   An **ALB Security Group** was configured to only allow inbound HTTP (port 80) from the internet.
    *   A **Container Security Group** was also configured to only allow inbound traffic from the ALB's Security Group ensuring that the containers are never directly accessible from the public internet.

## 6. Challenges & Troubleshooting (Lessons Learned)

*   **The Missing Route Table (ECS Deployment Failure):** Initially, the ECS tasks failed to deploy. I forgot to add a route to the internet through the Internet Gateway (IGW) on the route table. Fargate requires this outbound internet access to successfully reach out and pull the container image from ECR.
*   **The HTTPS Timeout:** After setting up everything, I tried accessing the ALB via https:// which resulted in a timeout. The Security Group and ALB Listener were only configured for http (Port 80) so my https request was dropped at the Security Group before it reached the load balancer. 

## 7. Real-World Value & Next Steps
*   **Cost Efficiency:** Fargate's pay-as-you-go model eliminates the cost of idle servers. You are billed only for the vCPU and RAM resources consumed while the containers are running.
*   **Future Scalability:** If this application experienced a sudden traffic spike, the next step would be to implement **ECS Service Auto Scaling** (Application Auto Scaling). This would automatically increase the desired task count based on metrics like CPU utilization or ALB Request Count, and scale down when traffic subsides.
