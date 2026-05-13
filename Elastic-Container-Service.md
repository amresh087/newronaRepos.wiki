## Elastic Container Service
 

<img width="701" height="536" alt="Screenshot 2026-05-13 at 1 03 34 PM" src="https://github.com/user-attachments/assets/17fd2407-d509-4b7a-9e7d-56bf8008a06e" />


### 1. Dockerfile

          FROM eclipse-temurin:17
          COPY target/loan-service.jar app.jar
          ENTRYPOINT ["java","-jar","app.jar"]


### 2. application.yml

          server:
            port: 8080

          spring:
            datasource:
              url: jdbc:postgresql://rds-url:5432/loan_db
              username: admin
              password: password

          management:
            endpoints:
              web:
                exposure:
                  include: health

### 3. ECS Task Definition

          {
            "family": "loan-service",

            "containerDefinitions": [
              {
                "name": "loan-container",

                "image":
                "123456.dkr.ecr.us-east-1.amazonaws.com/loan-service",

                "cpu": 512,
                "memory": 1024,

                "portMappings": [
                  {
                    "containerPort": 8080
                  }
                ]
              }
            ]
          }

### 4. ALB Terraform File

terraform/alb.tf

          # =========================================================
          # FILE NAME : ecs.tf
          # PURPOSE   : Create ECS Cluster + Task Definition
          #             + ECS Service + Auto Scaling
          # =========================================================
          provider "aws" {
            region = "us-east-1"
          }
          # =========================================================
          # ECS CLUSTER
          # =========================================================
          resource "aws_ecs_cluster" "main" {
            name = "loan-processing-cluster"
            tags = {
              Name = "loan-processing-cluster"
            }
          }
          # =========================================================
          # CLOUDWATCH LOG GROUP
          # =========================================================
          resource "aws_cloudwatch_log_group" "ecs_logs" {
            name = "/ecs/loan-service"
            retention_in_days = 7
          }
          # =========================================================
          # IAM ROLE FOR ECS TASK EXECUTION
          # =========================================================
          resource "aws_iam_role" "ecs_task_execution_role" {
            name = "ecsTaskExecutionRole"
            assume_role_policy = jsonencode({
              Version = "2012-10-17"
              Statement = [
                {
                  Effect = "Allow"
                  Principal = {
                    Service = "ecs-tasks.amazonaws.com"
                  }
                  Action = "sts:AssumeRole"
                }
              ]
            })
          }
          # =========================================================
          # ATTACH ECS EXECUTION POLICY
          # =========================================================
          resource "aws_iam_role_policy_attachment" "ecs_task_execution_policy" {
            role =
            aws_iam_role.ecs_task_execution_role.name
            policy_arn =
            "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
          }
          # =========================================================
          # ECS TASK DEFINITION
          # =========================================================
          resource "aws_ecs_task_definition" "loan_task" {
            family                   = "loan-service"
            network_mode             = "awsvpc"
            requires_compatibilities = ["FARGATE"]
            cpu    = "512"
            memory = "1024"
            execution_role_arn =
            aws_iam_role.ecs_task_execution_role.arn
            container_definitions = jsonencode([
              {
                name  = "loan-container"
                image =
                "123456789012.dkr.ecr.us-east-1.amazonaws.com/loan-service:latest"
                essential = true
                portMappings = [
                  {
                    containerPort = 8080
                    hostPort      = 8080
                    protocol      = "tcp"
                  }
                ]
                logConfiguration = {
                  logDriver = "awslogs"
                  options = {
                    awslogs-group         = "/ecs/loan-service"
                    awslogs-region        = "us-east-1"
                    awslogs-stream-prefix = "ecs"
                  }
                }
              }
            ])
          }
          # =========================================================
          # SECURITY GROUP FOR ECS
          # =========================================================
          resource "aws_security_group" "ecs_sg" {
            name   = "ecs-security-group"
            vpc_id = aws_vpc.main.id
            ingress {
              from_port = 8080
              to_port   = 8080
              protocol  = "tcp"
              security_groups = [
                aws_security_group.alb_sg.id
              ]
            }

            egress {
              from_port   = 0
              to_port     = 0
              protocol    = "-1"
              cidr_blocks = ["0.0.0.0/0"]
            }
          }
          # =========================================================
          # ECS SERVICE
          # =========================================================

          resource "aws_ecs_service" "loan_service" {
            name            = "loan-service"
            cluster         = aws_ecs_cluster.main.id
            task_definition =
            aws_ecs_task_definition.loan_task.arn
            desired_count = 2
            launch_type = "FARGATE"
            network_configuration {

              subnets = [
                aws_subnet.public_1.id,
                aws_subnet.public_2.id
              ]

              security_groups = [
                aws_security_group.ecs_sg.id
              ]

              assign_public_ip = true
            }

            load_balancer {

              target_group_arn =
              aws_lb_target_group.loan_tg.arn

              container_name = "loan-container"

              container_port = 8080
            }

            depends_on = [
              aws_lb_listener.http_listener
            ]
          }

          # =========================================================
          # AUTO SCALING TARGET
          # =========================================================

          resource "aws_appautoscaling_target" "ecs_target" {

            max_capacity = 20

            min_capacity = 2

            resource_id =
            "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.loan_service.name}"

            scalable_dimension =
            "ecs:service:DesiredCount"

            service_namespace = "ecs"
          }

          # =========================================================
          # AUTO SCALING POLICY
          # =========================================================

          resource "aws_appautoscaling_policy" "ecs_policy" {

            name = "loan-service-scaling-policy"

            policy_type = "TargetTrackingScaling"

            resource_id =
            aws_appautoscaling_target.ecs_target.resource_id

            scalable_dimension =
            aws_appautoscaling_target.ecs_target.scalable_dimension

            service_namespace =
            aws_appautoscaling_target.ecs_target.service_namespace

            target_tracking_scaling_policy_configuration {

              predefined_metric_specification {

                predefined_metric_type =
                "ALBRequestCountPerTarget"

                resource_label =
                "app/loan-processing-alb/123456789/targetgroup/loan-target-group/987654321"
              }

              target_value = 500

              scale_in_cooldown  = 60

              scale_out_cooldown = 60
            }
          }

          # =========================================================
          # OUTPUTS
          # =========================================================

          output "ecs_cluster_name" {

            value = aws_ecs_cluster.main.name
          }

          output "ecs_service_name" {

            value = aws_ecs_service.loan_service.name
          }


 In there are two type of lunch type
1. EC2
2. Forgot 




To deploy a Spring Boot application on AWS Elastic Container Service (ECS), you'll typically follow these general steps:

1. **Containerize your Spring Boot application**: You need to create a Docker image of your Spring Boot application. This involves writing a Dockerfile that defines the environment and dependencies required to run your application.

2. **Push Docker image to a container registry:** You need to push the Docker image to a container registry like Amazon Elastic Container Registry (ECR) so that ECS can access it during deployment.

3. **Set up ECS Cluster:** Create an ECS cluster where your containers will run. This involves defining task definitions, which specify how your containers should be run.

4. **Create ECS Service:** Define a service within ECS that manages your tasks. This includes specifying the number of tasks you want to run, the load balancer configuration (if applicable), and other settings.

5. **Configure Load Balancer (optional):** If your application requires load balancing, set up an Elastic Load Balancer (ELB) or Application Load Balancer (ALB) to distribute traffic to your ECS service.

## Here's a basic example:

### Dockerize your Spring Boot application:

Assuming you have a Spring Boot application with a Dockerfile like this:

**Dockerfile**


      FROM openjdk:11-jre-slim
      COPY target/my-spring-app.jar /app/my-spring-app.jar
      CMD ["java", "-jar", "/app/my-spring-app.jar"]

### Build the Docker image:

     docker build -t my-spring-app .
     Push Docker image to ECR:
     First, ensure you have the AWS CLI configured and Docker installed.

### Tag the Docker image:

      docker tag my-spring-app:latest <your-account-id>.dkr.ecr.<region>.amazonaws.com/my-spring-app:latest
     
### Push the Docker image to ECR:

     aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.<region>.amazonaws.com
     docker push <your-account-id>.dkr.ecr.<region>.amazonaws.com/my-spring-app:latest

### Set up ECS Cluster:

You can create an ECS cluster via the AWS Management Console or AWS CLI. You'll also need to create a task definition that specifies how your container should be run.

### Create ECS Service:

Define a service within ECS to manage your tasks. Specify the task definition, desired number of tasks, and any load balancer configuration.

### Configure Load Balancer (optional):

Set up an Elastic Load Balancer (ELB) or Application Load Balancer (ALB) to distribute traffic to your ECS service if required.