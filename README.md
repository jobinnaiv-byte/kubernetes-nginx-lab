# Kubernetes Nginx Lab

## Project Description

This project demonstrates how to deploy and manage Nginx in a local Kubernetes cluster using kind.

## Technologies

- Linux (Ubuntu Server)

- Docker

- Kubernetes

- kubectl

- kind

- Nginx

- YAML

## Features

- Deployment with 3 Nginx replicas

- CPU and memory requests and limits

- Rolling updates

- Pod monitoring with Metrics Server

- Application logs and troubleshooting

## Resource Configuration

- CPU Request: 50m

- CPU Limit: 200m

- Memory Request: 32Mi

- Memory Limit: 128Mi

## Deployment

Apply the Kubernetes manifest:

    kubectl apply -f deployment.yaml

Check the deployment:

    kubectl get deployments
    kubectl get pods

## Monitoring

Check resource usage:

    kubectl top nodes
    kubectl top pods

View application logs:

    kubectl logs deployment/nginx-demo

## Troubleshooting

During this lab, I practiced:

- Checking Pod status and restart counts

- Reading Kubernetes events

- Investigating container termination reasons

- Testing HTTP responses with curl

- Finding HTTP 200 and 404 responses in Nginx logs

## Project Goal

- Practice Kubernetes deployment, monitoring, resource management, and troubleshooting as part of my Junior DevOps training.
## Kubernetes Service

The ClusterIP Service provides internal access to Nginx.

Apply the Service manifest:

    kubectl apply -f service.yaml

Check the Service and endpoints:

    kubectl get svc
    kubectl get endpointslices

## Health Checks

- Liveness Probe checks application health.
- Readiness Probe checks traffic readiness.
- Liveness check interval: 10 seconds.
- Readiness check interval: 5 seconds.

## Readiness Failure Simulation

- Created a separate test Pod.
- Simulated HTTP 404 probe failures.
- Investigated Kubernetes events and logs.
- Restored readiness without container restarts.
- Verified HTTP 200 responses.
- Removed the test Pod.

## Kubernetes ConfigMap

- Created a ConfigMap with custom HTML content.
- Mounted ConfigMap using volumes and volumeMounts.
- Configured a read-only volume.
- Updated the website without rebuilding the Docker image.
- Verified automatic configuration updates.
- Confirmed zero container restarts.
- Tested website access using NodePort and curl.

## Kubernetes Secrets

- Created an Opaque Secret.
- Practiced Base64 encoding and decoding.
- Injected Secrets using secretKeyRef.
- Mounted Secrets as read-only volumes.
- Inspected secret file permissions.
- Verified password presence without exposing values.
- Compared environment and volume updates.
- Removed temporary test resources.
- Kept secret manifests outside the Git repository.
