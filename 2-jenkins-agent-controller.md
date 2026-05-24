What you're building is:

```text
Jenkins Controller (EC2)
        │
        │ JNLP Port 5000
        ▼
ECS Fargate Jenkins Agents (Dynamic)
```
---

# Phase 1: Launch Jenkins Controller EC2

## Step 1: Create EC2 Instance

Launch Ubuntu EC2:

| Setting  | Value                   |
| -------- | ----------------------- |
| Name     | jenkins-controller      |
| AMI      | Ubuntu 24.04 LTS        |
| Type     | t3.medium (recommended) |
| Storage  | 20 GiB                  |
| Key Pair | Your key pair           |

---

## Step 2: Security Group

Create security group:

| Type       | Port | Source   |
| ---------- | ---- | -------- |
| SSH        | 22   | My IP    |
| HTTP       | 8080 | Anywhere |
| Custom TCP | 5000 | Anywhere |

Port 5000 is required for inbound Jenkins agents.

---

## Step 3: Attach Elastic IP

EC2 → Elastic IPs

Allocate Elastic IP.

Associate it with:

```text
jenkins-controller
```

Example:

```text
34.250.xxx.xxx
```

---

# Phase 2: Install Jenkins

SSH into controller:

```bash
ssh -i jenkins.pem ubuntu@ELASTIC_IP
```

Update:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Java:

```bash
sudo apt install fontconfig openjdk-21-jre -y
```

Verify:

```bash
java -version
```

---

## Install Jenkins

Add key:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
```

Repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Install:

```bash
sudo apt update
sudo apt install jenkins -y
```

Start:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Verify:

```bash
sudo systemctl status jenkins
```

---

# Step 4: Unlock Jenkins

Get password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open:

```text
http://ELASTIC_IP:8080
```

Install suggested plugins.

Create admin user.

---

# Phase 3: Install AWS CLI

```bash
sudo apt install unzip -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
-o "awscliv2.zip"

unzip awscliv2.zip

sudo ./aws/install
```

Verify:

```bash
aws --version
```

---

# Phase 4: IAM Role for Jenkins Controller

Do NOT store AWS keys inside Jenkins.

Attach IAM Role to EC2.

Create role:

Example:

```text
JenkinsControllerRole
```

Policies:

* AmazonECS_FullAccess
* AmazonEC2ContainerRegistryFullAccess
* IAMFullAccess (lab only)

Attach role to EC2.

Verify:

```bash
aws sts get-caller-identity
```

You should see your account.

---

# Phase 5: Create ECS Cluster

```bash
aws ecs create-cluster \
--cluster-name jenkins-ecs-cluster \
--region eu-west-1 \
--capacity-providers FARGATE \
--default-capacity-provider-strategy capacityProvider=FARGATE,weight=1 \
--settings name=containerInsights,value=enabled
```

Verify:

```bash
aws ecs list-clusters
```

---

## Phase 6: Create ECS Task Execution Role (Detailed Guide)

This role is required because your ECS Fargate agent containers need permission to:

* Pull images from ECR/Docker Hub
* Write logs to CloudWatch
* Allow Jenkins to launch ECS tasks
* Pass IAM roles to ECS tasks

---

# Method 1: AWS Console (Recommended for Learning)

## Step 6.1: Open IAM

Go to:

[AWS IAM Console](https://console.aws.amazon.com/iam/?utm_source=chatgpt.com)

Navigate:

```text
IAM → Roles
```

Click:

```text
Create Role
```

---

## Step 6.2: Select Trusted Entity

Choose:

```text
AWS Service
```

Use Case:

```text
Elastic Container Service
```

Then select:

```text
Elastic Container Service Task
```

Click:

```text
Next
```

---

## Step 6.3: Attach Managed Policy

Search:

```text
AmazonECSTaskExecutionRolePolicy
```

Check:

```text
AmazonECSTaskExecutionRolePolicy
```

This policy grants:

```text
ecr:GetAuthorizationToken
logs:CreateLogStream
logs:PutLogEvents
ecr:BatchGetImage
```

Click:

```text
Next
```

---

## Step 6.4: Name the Role

Role Name:

```text
ecsTaskExecutionRole
```

Description:

```text
Role used by Jenkins ECS Fargate agents
```

Click:

```text
Create Role
```

---

# Step 6.5: Add Extra Permissions

After role creation:

Open:

```text
IAM → Roles → ecsTaskExecutionRole
```

Click:

```text
Add Permissions
```

Choose:

```text
Create Inline Policy
```

---

## Step 6.6: JSON Policy

Switch to:

```text
JSON
```

Paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:RunTask",
        "ecs:RegisterTaskDefinition",
        "ecs:DescribeTasks",
        "ecs:DescribeClusters",
        "ecs:DescribeServices",
        "ecs:DescribeTaskDefinition",
        "ecs:ListClusters",
        "ecs:ListServices",
        "ecs:ListTaskDefinitions",
        "ecs:ListTasks",
        "ecs:StopTask",
        "ecs:DescribeContainerInstances",
        "ecs:ListContainerInstances",
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "iam:PassRole"
      ],
      "Resource": "*"
    }
  ]
}
```

Click:

```text
Next
```

Policy Name:

```text
JenkinsAgentPermissions
```

Click:

```text
Create Policy
```

---

# Step 6.7: Verify Trust Relationship

Inside role:

```text
Trust Relationships
```

Should contain:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

If yes:

✅ Correct

---

# Step 6.8: Copy Role ARN

Inside role summary copy:

Example:

```text
arn:aws:iam::021097241246:role/ecsTaskExecutionRole
```

Save it somewhere.

You will use it in:

```json
"executionRoleArn": "arn:aws:iam::021097241246:role/ecsTaskExecutionRole"
```

inside ECS Task Definition.

---

# Verify Role Using AWS CLI

Run on Jenkins EC2:

```bash
aws iam get-role \
--role-name ecsTaskExecutionRole
```

Expected:

```json
{
  "Role": {
    "RoleName": "ecsTaskExecutionRole",
    ...
  }
}
```

---
# Phase 7: Create ECS Task Definition for Jenkins Agents 

The ECS Task Definition is the blueprint that tells ECS Fargate:

```text
When Jenkins asks for an agent:
- Which Docker image to use?
- How much CPU?
- How much RAM?
- Which IAM role?
- Which network mode?
```

---

# Step 7.1: Open ECS Console

Go to:

[Amazon ECS Console](https://console.aws.amazon.com/ecs/?utm_source=chatgpt.com)

Navigate:

```text
Amazon ECS
  → Task Definitions
```

Click:

```text
Create new task definition
```

---

# Step 7.2: Select Launch Type

Choose:

```text
Fargate
```

Why?

```text
EC2 = You manage servers

Fargate = AWS manages servers
```

For dynamic Jenkins agents:

```text
Use Fargate
```

Click:

```text
Next
```

---

# Step 7.3: Configure Task Definition

## Task Definition Family

Enter:

```text
jenkins-agent
```

This becomes:

```text
jenkins-agent:1
jenkins-agent:2
jenkins-agent:3
...
```

Every modification creates a new revision.

---

# Step 7.4: Infrastructure Requirements

Launch Type:

```text
AWS Fargate
```

Operating System:

```text
Linux/X86_64
```

---

# Step 7.5: Task Role

For now:

```text
None
```

You can add a task role later if builds need AWS access.

---

# Step 7.6: Task Execution Role

Select:

```text
ecsTaskExecutionRole
```

The role created in Phase 6.

Example:

```text
arn:aws:iam::<account-id>:role/ecsTaskExecutionRole
```

---

# Step 7.7: Network Mode

Choose:

```text
awsvpc
```

This is mandatory for Fargate.

Every Jenkins agent gets:

```text
Own ENI
Own Private IP
Own Security Group
```

---

# Step 7.8: CPU Configuration

Choose:

```text
0.5 vCPU
```

Equivalent:

```text
512 CPU units
```

Good for:

* Jenkins builds
* Docker builds
* Maven
* NodeJS

---

# Step 7.9: Memory Configuration

Choose:

```text
1 GB
```

Equivalent:

```text
1024 MB
```

---

# Recommended

| CPU  | Memory |
| ---- | ------ |
| 512  | 1024   |
| 1024 | 2048   |

Start with:

```text
512
1024
```

---

# Step 7.10: Add Container

Click:

```text
Add container
```

---

## Container Name

Enter:

```text
jenkins-agent
```

---

## Image URI

Enter:

```text
jenkins/inbound-agent:latest
```

This image contains:

```text
agent.jar
Java
JNLP client
```

Required by Jenkins ECS plugin.

---

# Step 7.11: Essential Container

Keep checked:

```text
Essential = Yes
```

---

# Step 7.12: Port Mappings

Leave empty.

Do NOT expose:

```text
5000
8080
80
```

The agent connects outbound to Jenkins.

---

# Step 7.13: Environment Variables

Leave empty.

The ECS plugin automatically injects:

```text
JENKINS_URL
JENKINS_SECRET
JENKINS_AGENT_NAME
```

---

# Step 7.14: Storage

Leave default.

No volumes required initially.

---

# Step 7.15: Logging (Recommended)

Scroll to:

```text
Log Collection
```

Enable:

```text
Use awslogs
```

---

## Log Group

Create:

```text
/ecs/jenkins-agent
```

---

## Region

```text
eu-west-1
```

---

## Stream Prefix

```text
ecs
```

This helps debugging.

---

# Step 7.16: Review Container

Verify:

```text
Container Name:
jenkins-agent

Image:
jenkins/inbound-agent:latest
```

Click:

```text
Add
```

---

# Step 7.17: Review Entire Task Definition

You should have:

```text
Family:
jenkins-agent

Launch Type:
Fargate

OS:
Linux

CPU:
512

Memory:
1024

Execution Role:
ecsTaskExecutionRole

Network:
awsvpc

Container:
jenkins-agent
```

---

# Step 7.18: Create Task Definition

Click:

```text
Create
```

AWS creates:

```text
jenkins-agent:1
```

Revision 1.

---

# Step 7.19: Verify Task Definition

Open:

```text
Task Definitions
```

You should see:

```text
jenkins-agent
```

Click it.

Verify:

```text
Revision: 1
Status: Active
```

---

# Step 7.20: Copy Task Definition Name

Remember:

```text
jenkins-agent
```

and revision:

```text
1
```

Later in Jenkins ECS Cloud configuration:

```text
Task Definition Override:
jenkins-agent:1
```

or newer revision.

---

# Alternative: Create Using JSON

If using JSON editor, your task definition should look similar to:

```json
{
  "family": "jenkins-agent",
  "networkMode": "awsvpc",
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "containerDefinitions": [
    {
      "name": "jenkins-agent",
      "image": "jenkins/inbound-agent:latest",
      "essential": true
    }
  ]
}
```

---

# Verification Before Moving to Phase 8

Run on Jenkins EC2:

```bash
aws ecs describe-task-definition \
--task-definition jenkins-agent
```

You should receive JSON showing:

```text
family: jenkins-agent
revision: 1
status: ACTIVE
```

If you see that, your ECS Task Definition is ready for **Phase 8: Configure Security Groups, Subnets, and Networking for Fargate Agents**.

---

# Phase 8: ECS Security Group

Create SG:

Example:

```text
jenkins-ecs-agent-sg
```

Inbound:

| Type       | Port |
| ---------- | ---- |
| Custom TCP | 5000 |

Source:

```text
jenkins-controller-sg
```

Preferred over 0.0.0.0/0.

---

# Phase 9: Jenkins Agent Port Configuration

Open:

```text
Manage Jenkins
→ Security
```

Agent section:

Change:

```text
Random
```

to

```text
Fixed
```

Port:

```text
5000
```

Save.

---

# Verify Port

Controller:

```bash
sudo ss -tulpn | grep 5000
```

Expected:

```text
0.0.0.0:5000
```

---

# Phase 10: Install ECS Plugin

Open:

```text
Manage Jenkins
→ Plugins
```

Install:

```text
Amazon ECS
Pipeline
Docker 
```

---

# Phase 11: Configure Amazon ECS Cloud in Jenkins

## Objective

Configure Jenkins to communicate with Amazon ECS and dynamically provision Fargate agents whenever a pipeline requests a specific label.

---

# Step 11.1: Open Cloud Configuration

Navigate to:

```text
Manage Jenkins
→ Clouds
→ New Cloud
```

---

# Step 11.2: Create ECS Cloud

Fill:

```text
Name:
ecs-cloud
```

Cloud Type:

```text
Amazon EC2 Container Service Cloud
```

Click:

```text
Create
```

---

# Step 11.3: Configure Basic ECS Settings

You will see:

```text
Cloud ecs-cloud Configuration
```

Fill:

### Amazon ECS Credentials

```text
- none -
```

Reason:

```text
Jenkins EC2 already has an IAM Role attached.
The ECS plugin automatically uses the EC2 instance profile.
```

No Access Key or Secret Key required.

---

### Assumed Role ARN

Leave blank.

```text
(empty)
```

---

### Amazon ECS Region Name

Select:

```text
ap-south-1
```

(Mumbai Region)

---

### ECS Cluster

Select:

```text
jenkins-ecs-cluster
```

from the dropdown.

At this stage Jenkins verifies it can communicate with ECS.

---

# Step 11.4: Open Advanced Section

Click:

```text
Advanced
```

This section is above the ECS Agent Template section.

---

# Step 11.5: Configure Controller Settings

These settings control how Jenkins communicates with ECS agents.

---

### Maximum Agents

Set:

```text
10
```

Meaning:

```text
Maximum 10 ECS agents can exist simultaneously.
```

---

### Maximum Tasks

Set:

```text
10
```

Meaning:

```text
Maximum 10 ECS tasks can be provisioned.
```

---

### Number of Executors per Agent

Set:

```text
5
```

Meaning:

```text
Each ECS agent can execute up to 5 builds.
```

(For learning/lab setup.)

Production commonly uses:

```text
1
```

for better isolation.

---

### Tunnel Connection Through

This is extremely important.

Set:

```text
13.235.172.246:5000
```

Replace with your Elastic IP if it changes.

Important:

✅ Correct

```text
13.235.172.246:5000
```

❌ Wrong

```text
http://13.235.172.246:5000
```

❌ Wrong

```text
https://13.235.172.246:5000
```

This field tells Fargate agents where to connect.

---

### Service Timeout

Keep:

```text
300
```

seconds.

---

### ECS Task Retention Timeout

Keep:

```text
10
```

minutes.

---

### Container Cleanup Timeout

Keep:

```text
5
```

minutes.

---

### ECS Task CPU Reserved

Keep:

```text
0
```

(Default)

---

# Step 11.6: Save Cloud Configuration

Before adding templates:

Click:

```text
Apply
```

Then:

```text
Save
```

---

# Verification

After saving:

Navigate again:

```text
Manage Jenkins
→ Clouds
→ ecs-cloud
```

Verify:

```text
Region:
ap-south-1

Cluster:
jenkins-ecs-cluster

Tunnel:
13.235.172.246:5000

Executors Per Agent:
5
```

# Phase 12: Configure ECS Agent Template
---

# Step 12.1: Open ECS Cloud

Navigate:

```text
Manage Jenkins
→ Clouds
→ ecs-cloud
```

Scroll down to:

```text
ECS Agent Templates
```

Click:

```text
Add
```

A new template section will appear.

---

# Step 12.2: Configure Basic Template Information

### Label

Enter:

```text
docker
```

Purpose:

```text
Pipelines using:

agent {
    label 'docker'
}

will use this template.
```

---

### Template Name

Enter:

```text
ecs-agent
```

Purpose:

```text
Internal template identifier.
```

---

### Agent Container Name

Enter:

```text
jenkins-agent
```

Important:

This must match the container name inside ECS Task Definition.

Your task definition shows:

```text
Container: jenkins-agent
```

Therefore:

```text
Agent Container Name = jenkins-agent
```

---

### Task Definition Override

Enter:

```text
jenkins-agent:1
```

Where:

```text
jenkins-agent = Task Definition Family
1 = Revision Number
```

Verify in AWS:

```text
ECS
→ Task Definitions
→ jenkins-agent
→ Revision 1
```

If revision becomes 2 later:

```text
jenkins-agent:2
```

---

# Step 12.3: Container Settings

### Docker Image

Keep:

```text
jenkins/inbound-agent:latest
```

This is the Jenkins agent container.

---

### Secrets Manager ARN

Leave blank.

```text
(empty)
```

Not needed currently.

---

# Step 12.4: Compute Configuration

### Launch Type

Select:

```text
FARGATE
```

NOT:

```text
EC2
```

---

### Operating System Family

Select:

```text
LINUX
```

NOT:

```text
WINDOWS_SERVER_2019_FULL
```

---

### CPU Architecture

Select:

```text
X86_64
```

---

### Use Default Capacity Provider

Leave unchecked.

```text
☐
```

---

### Capacity Provider Strategy

Leave empty.

No configuration required.

---

# Step 12.5: Network Configuration

### Network Mode

Select:

```text
AWSVPC
```

Required for Fargate.

---

### Filesystem Root

Keep:

```text
/home/jenkins
```

This is where Jenkins workspace will be created.

Example:

```text
/home/jenkins/workspace/
```

---

### Platform Version

Keep:

```text
LATEST
```

---

# Step 12.6: Memory Configuration

Your ECS Task Definition:

```json
"cpu": "512",
"memory": "1024"
```

Therefore configure:

### Soft Memory Reservation

```text
1024
```

---

### Hard Memory Reservation

```text
0
```

or leave empty if Jenkins allows.

Explanation:

```text
Soft Memory = Guaranteed memory
Hard Memory = Maximum limit
```

---

# Step 12.7: CPU Configuration

### CPU Units

Enter:

```text
512
```

Equivalent:

```text
0.5 vCPU
```

Matches ECS Task Definition.

---

### Ephemeral Storage

Leave blank.

AWS default:

```text
20 GiB
```

---

# Step 12.8: Subnets Configuration

Enter all three subnets separated by commas:

```text
subnet-0bf61e47583ad85f1,
subnet-01d6b17aa94469aca,
subnet-0405629d5b3ce51bd
```

Purpose:

```text
Allows ECS to launch agents in multiple Availability Zones.
```

---

# Step 12.9: Security Group

Enter:

```text
sg-0cd56ab30516d8f6c
```

Purpose:

```text
Controls traffic for ECS agent containers.
```

This security group must allow:

```text
Outbound:
All Traffic

Inbound:
Not required for Jenkins agents
```

---

# Step 12.10: Assign Public IP

Enable:

```text
☑ Assign Public IP
```

This is required because:

```text
Fargate Agent
     │
     ▼
Internet
     │
     ▼
Jenkins Elastic IP
```

Without a public IP, the agent may not reach Jenkins.

---

# Step 12.11: Advanced Section (Inside Agent Template)

Expand:

```text
Advanced
```

Most fields can remain default.

---

### Shared Memory Size

Leave empty.

---

### DNS Search Domains

Leave empty.

---

### DNS Servers

Leave empty.

---

### Extra Hosts

Leave empty.

---

### Mount Points

Leave empty.

---

### Port Mappings

Leave empty.

---

### Environment Variables

Leave empty.

Jenkins automatically injects:

```text
JENKINS_URL
JENKINS_SECRET
JENKINS_AGENT_NAME
```

---

### Log Driver

Leave default.

---

### Ulimits

Leave empty.

---

### Placement Strategy

Leave empty.

---

### Constraints

Leave empty.

---

# Step 12.12: Save Template

After verifying all fields:

Click:

```text
Apply
```

Then:

```text
Save
```

---

# Step 12.13: Verify Template Creation

Navigate:

```text
Manage Jenkins
→ Clouds
→ ecs-cloud
```

You should see:

```text
ECS Agent Template
```

with:

```text
Label:
docker

Template:
ecs-agent

Launch Type:
FARGATE

Task Definition:
jenkins-agent:1
```

---

# What Happens Internally?

When a pipeline runs:

```groovy
pipeline {
    agent {
        label 'docker'
    }
}
```

Flow:

```text
Pipeline starts
        │
        ▼
Jenkins searches label "docker"
        │
        ▼
Finds ECS Template
        │
        ▼
Calls ECS RunTask API
        │
        ▼
Fargate launches container
        │
        ▼
jenkins/inbound-agent starts
        │
        ▼
Agent connects to Jenkins
        │
        ▼
Pipeline executes
        │
        ▼
Task stops automatically
```

At the end of Phase 12, you should be able to go to:

```text
Manage Jenkins
→ Nodes
```

and later see nodes such as:

```text
ecs-cloud-docker-xxxxx
```

appear automatically whenever a pipeline is triggered.

# Phase 13: Create and Run Your First ECS Fargate Pipeline

---

# Step 13.1: Go to Jenkins Dashboard

Open Jenkins:

```text
http://YOUR-ELASTIC-IP:8080
```

Example:

```text
http://13.235.172.246:8080
```

Login to Jenkins.

---

# Step 13.2: Create a New Job

From Dashboard click:

```text
New Item
```

Located on the left sidebar.

---

# Step 13.3: Enter Job Name

Job Name:

```text
ecs-test
```

You can choose any name, but for documentation use:

```text
ecs-test
```

---

# Step 13.4: Select Pipeline

Scroll down and select:

```text
Pipeline
```

NOT:

```text
Freestyle Project
```

NOT:

```text
Multi-configuration Project
```

NOT:

```text
Folder
```

Choose:

```text
Pipeline
```

Click:

```text
OK
```

---

# Step 13.5: Configure General Section

You will enter:

```text
ecs-test
→ Configuration
```

General section appears.

---

### Description

Optional:

```text
Testing ECS Fargate Dynamic Agents
```

---

### Discard Old Builds

Optional but recommended.

Tick:

```text
Discard old builds
```

Configure:

```text
Days to keep builds: 7
Max builds to keep: 20
```

---

# Step 13.6: Pipeline Section

Scroll all the way down.

Find:

```text
Pipeline
```

---

### Definition

Select:

```text
Pipeline Script
```

NOT:

```text
Pipeline script from SCM
```

For testing we use:

```text
Pipeline Script
```

---

# Step 13.7: Add Pipeline Code

Delete any existing content.

Paste:

```groovy
pipeline {
    agent {
        label 'docker'
    }

    stages {
        stage('Test') {
            steps {
                sh 'hostname'
                sh 'java -version'
            }
        }
    }
}
```

---

# Understanding This Pipeline

### Agent Section

```groovy
agent {
    label 'docker'
}
```

Meaning:

```text
Find a Jenkins node with label docker.
```

Jenkins checks:

```text
Manage Jenkins
→ Clouds
→ ECS Template
```

Finds:

```text
Label = docker
```

Then launches a Fargate task.

---

### Stage Section

```groovy
stage('Test')
```

Creates a stage called:

```text
Test
```

visible in pipeline logs.

---

### First Command

```groovy
sh 'hostname'
```

Shows:

```text
Which ECS container is running the build.
```

Expected output:

```text
ip-172-31-xx-xx.ap-south-1.compute.internal
```

---

### Second Command

```groovy
sh 'java -version'
```

Shows:

```text
Java installed inside agent container.
```

Expected:

```text
openjdk version "21.x.x"
```

---

# Step 13.8: Save Pipeline

Click:

```text
Save
```

---

# Step 13.9: Verify Dashboard

You should now see:

```text
ecs-test
```

on Jenkins dashboard.

Status:

```text
Not built yet
```

---

# Step 13.10: Start Build

Open:

```text
ecs-test
```

Click:

```text
Build Now
```

from left sidebar.

---

# What Happens Internally

Immediately after clicking:

```text
Build Now
```

Jenkins performs:

```text
Pipeline Started
       ↓
Search Label "docker"
       ↓
Find ECS Template
       ↓
Call ECS RunTask API
       ↓
Create Fargate Task
       ↓
Start Jenkins Agent Container
       ↓
Agent Connects to Port 5000
       ↓
Execute Pipeline
```

---

# Step 13.11: Monitor Build Queue

Click:

```text
Build History
```

You may briefly see:

```text
Still waiting to schedule task
```

This is normal.

Why?

```text
ECS is creating a new Fargate task.
```

Usually takes:

```text
30–90 seconds
```

---

# Step 13.12: Check ECS Task Creation

While build is running:

Open AWS:

```text
AWS Console
→ ECS
→ Clusters
→ jenkins-ecs-cluster
→ Tasks
```

You should see:

```text
Status: RUNNING
```

Task Definition:

```text
jenkins-agent:1
```

---

# Step 13.13: Open Console Output

Back in Jenkins:

Click:

```text
Build #1
→ Console Output
```

Expected:

```text
Started by user

[Pipeline] Start of Pipeline

Still waiting to schedule task

Running on ecs-cloud-docker-xxxxx

[Pipeline] stage

[Test]

+ hostname

ip-172-31-xx-xx.ap-south-1.compute.internal

+ java -version

openjdk version "21.x.x"

Finished: SUCCESS
```

---

# Step 13.14: Verify Dynamic Agent Creation

Navigate:

```text
Manage Jenkins
→ Nodes
```

During build you will see:

```text
ecs-cloud-docker-xxxxx
```

Example:

```text
ecs-cloud-docker-msrgl
```

This node is created automatically.

---

# Step 13.15: Verify Automatic Cleanup

Wait 2–5 minutes after build completion.

Go to:

```text
AWS ECS
→ Cluster
→ Tasks
```

The task should disappear or move to:

```text
STOPPED
```

This proves:

```text
Dynamic provisioning works.
```

---

# Success Criteria

Your setup is successful if:

### Jenkins

```text
Build Status = SUCCESS
```

### ECS

```text
Task Created Automatically
```

### Fargate Agent

```text
Connected Automatically
```

### Pipeline

```text
hostname executed
java -version executed
```

### Cleanup

```text
Task Removed Automatically
```

---

