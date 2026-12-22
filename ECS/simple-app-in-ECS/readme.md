# ECS EC2 Deployment Practical – Node.js App on AWS

## Objective

Deploy a Dockerized Node.js application on Amazon ECS using the EC2 launch type.

---

# Steps Followed

## 1. Create Node.js App

Created a simple Express application.

### Commands

```bash
mkdir ecs-demo-app
cd ecs-demo-app
npm init -y
npm install express
```
### app.js

```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('ECS EC2 Deployment Successful');
});

app.listen(3000, '0.0.0.0');
```

---

## 2. Dockerize the Application

### Dockerfile

```dockerfile
FROM node:18

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

### Build Docker Image

```bash
docker build -t ecs-demo-app .
```

### Run Locally

```bash
docker run -p 3000:3000 ecs-demo-app
```

---

## 3. Push Image to Amazon ECR

### Create ECR Repository

```text
ECR → Create Repository
```


### Authenticate Docker

```bash
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-2.amazonaws.com
```

### Tag Image

```bash
docker tag ecs-demo-app:latest <account-id>.dkr.ecr.us-east-2.amazonaws.com/ecs-demo-app:latest
```

### Push Image

```bash
docker push <account-id>.dkr.ecr.us-east-2.amazonaws.com/ecs-demo-app:latest
```
![alt text](repo.png)
---

## 4. Create ECS Cluster

```text
ECS → Create Cluster
```

### Configuration Used

| Setting          | Value                              |
| ---------------- | ---------------------------------- |
| Infrastructure   | Fargate and Self-managed instances |
| Instance Type    | t2.micro                           |
| AMI              | Amazon Linux 2023                  |
| Desired Capacity | 1                                  |
| Public IP        | Enabled                            |

---
![alt text](cluster.png)

## 5. Create Task Definition

```text
ECS → Task Definitions → Create
```
```
{
  "family": "ecs-demo-task",
  "networkMode": "bridge",
  "requiresCompatibilities": [
    "EC2"
  ],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::xxxxxxxxxx:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "ecs-demo-container",
      "image": "xxxxxxxxxxx.dkr.ecr.us-east-2.amazonaws.com/ecs-demo-app:latest",
      "essential": true,
      "memoryReservation": 256,
      "memory": 512,
      "portMappings": [
        {
          "containerPort": 3000,
          "hostPort": 3000,
          "protocol": "tcp"
        }
      ]
    }
  ]
}
```
### Configuration Used

| Setting        | Value  |
| -------------- | ------ |
| Launch Type    | EC2    |
| Network Mode   | bridge |
| CPU            | 256    |
| Memory         | 512    |
| Container Port | 3000   |
| Host Port      | 3000   |

---

## 6. Create ECS Service

```text
ECS → Cluster → Services → Create
```

### Configuration Used

| Setting             | Value          |
| ------------------- | -------------- |
| Launch Type         | EC2            |
| Service Type        | Replica        |
| Desired Tasks       | 1              |
| Deployment Strategy | Rolling Update |
| Load Balancer       | None           |

---

## 7. Verify Deployment

Checked:

```text
Cluster → Tasks → RUNNING
```

Accessed application using:

```text
http://EC2_PUBLIC_IP:3000
```
![alt text](tasks.png)

![alt text](terminal.png)


---

# Issues Faced

## ECS Container Instance Not Registering

### Cause

EC2 instance had no outbound internet access.

### Fix

* Enabled Public IP
* Verified Route Table
* Enabled VPC DNS Resolution
* Restarted instance

---

## SSH Not Working

### Fix

Allowed inbound SSH (Port 22) in Security Group.

---

## Application Not Accessible

### Fix

Used:

```javascript
app.listen(3000, '0.0.0.0')
```
