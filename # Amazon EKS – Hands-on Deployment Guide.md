# Amazon EKS – Hands-on Deployment Guide

## Project Overview

This project demonstrates how to create an Amazon EKS cluster, connect worker nodes, deploy an application, expose it to the internet and test Kubernetes scaling.

**Architecture:**

```text
                  Internet
                     |
              AWS Load Balancer
                     |
              Kubernetes Service
                     |
              EKS Cluster
                     |
              Worker Node Group
                 /       \
             Worker 1   Worker 2
                 \       /
                Nginx Pods
```

## Prerequisites

- AWS account
- Amazon EKS cluster: `my-eks-demo`
- Managed node group: `demo-workers-2`
- Worker node IAM role with the required EKS worker permissions
- AWS CloudShell access

## Step 1: Verify the Node Group

1. Open AWS Console.
2. Navigate to **Amazon EKS → Clusters**.
3. Select `my-eks-demo`.
4. Open the **Compute** tab.
5. Select your managed node group.
6. Confirm the node group status is `Active`.
7. Open the **Nodes** tab and verify that the worker nodes have joined.

**Expected result:** Worker nodes should appear in the node group.

## Step 2: Connect to the EKS Cluster

1. Open the EKS cluster page.
2. Select the cluster connection instructions.
3. Open AWS CloudShell using the terminal icon in the AWS Console.
4. Configure your Kubernetes access using the connection instructions.

Run:

```bash
kubectl get nodes
```

**Expected output:** Your worker nodes should appear with status `Ready`.

## Step 3: Deploy an Nginx Application

Create an Nginx deployment with two replicas.

```bash
kubectl create deployment nginx-demo \
  --image=nginx \
  --replicas=2
```

Check the deployment:

```bash
kubectl get deployments
```

Check the pods:

```bash
kubectl get pods -o wide
```

**Expected result:** Two Nginx pods should be running.

## Step 4: Expose the Application

Create a Kubernetes Service of type LoadBalancer.

```bash
kubectl expose deployment nginx-demo \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80
```

Check the service:

```bash
kubectl get services
```

Wait for the `EXTERNAL-IP` column to show the load balancer hostname.

**Note:** AWS may take a few minutes to provision the load balancer. Your AWS account may incur additional charges.

## Step 5: Access Nginx in a Browser

1. Copy the hostname from the `EXTERNAL-IP` column.
2. Open a browser.
3. Enter:

```text
http://YOUR-LOAD-BALANCER-HOSTNAME
```

**Expected result:**

You should see the Nginx welcome page.

## Step 6: Test Kubernetes Scaling

Initially, the deployment has two replicas.

Scale it to four:

```bash
kubectl scale deployment nginx-demo --replicas=4
```

Verify:

```bash
kubectl get pods
```

**Expected result:** Four Nginx pods should be running.

This demonstrates Kubernetes horizontal scaling by increasing the number of application replicas.

## Step 7: Test Self-Healing

Kubernetes automatically recreates failed or deleted pods when they are managed by a Deployment.

List the pods:

```bash
kubectl get pods
```

Delete one pod using its actual name:

```bash
kubectl delete pod POD_NAME
```

Check the pods again:

```bash
kubectl get pods
```

**Expected result:** Kubernetes creates a replacement pod to maintain the desired replica count.

## Step 8: View Resources in AWS Console

Navigate to:

**EKS → Clusters → my-eks-demo → Resources**

Explore:

- Workloads → Deployments
- Workloads → Pods
- Services and networking → Services

You can inspect the Nginx deployment, pods and Service from the AWS Console, subject to the required Kubernetes access permissions.

## Step 9: Clean Up Resources

Clean up the application first.

```bash
kubectl delete service nginx-demo
kubectl delete deployment nginx-demo
```

Then use the AWS Console:

1. Open **EKS → Clusters → my-eks-demo → Compute**.
2. Delete the managed node group.
3. Wait for deletion to finish.
4. Delete the EKS cluster.

Check EC2, Load Balancers, NAT Gateways, EBS volumes and other resources for anything left behind.

**Important:** EKS clusters, EC2 instances, load balancers and networking resources can incur charges. Delete resources you no longer need.

## Troubleshooting

### Issue 1: Worker nodes fail to join the cluster

Possible causes:

- Incorrect worker node IAM role permissions.
- Incorrect subnet or security group configuration.
- Worker nodes cannot reach the EKS API endpoint.
- Incorrect or unsupported custom AMI configuration.

Suggested checks:

- Verify the worker node IAM role.
- Check subnet routing and security groups.
- Check cluster endpoint access.
- Prefer the EKS-optimized Amazon Linux 2023 AMI when creating a standard managed node group.

### Issue 2: Pods remain in Pending state

Check:

```bash
kubectl describe pod POD_NAME
```

Look at the Events section for scheduling or resource errors.

### Issue 3: Load balancer hostname remains Pending

Check:

```bash
kubectl get services
```

Also verify subnet tags, permissions and load balancer provisioning events.

