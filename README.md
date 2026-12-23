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

## Kubernetes RBAC

- Created a dedicated ServiceAccount.
- Defined a namespace-scoped Role using YAML.
- Assigned permissions using RoleBinding.
- Applied the principle of least privilege.
- Verified permissions using kubectl auth can-i.
- Allowed get, list and watch operations on Pods.
- Verified that Pod creation and deletion were denied.
- Verified that get access to Secrets was denied.
- Tested namespace access boundaries.
- Inspected ClusterRoles and ClusterRoleBindings.
- Reviewed the built-in cluster-admin role.
- Verified permission revocation after deleting RoleBinding.
- Removed temporary RBAC resources.
- Verified that all three Nginx Pods were running.

## Kubernetes Security Context

- Compared host and container user identities.
- Created a dedicated BusyBox test Pod.
- Configured runAsUser and runAsGroup.
- Enforced non-root execution using runAsNonRoot.
- Disabled privilege escalation.
- Verified NoNewPrivs changed from 0 to 1.
- Configured a read-only root filesystem.
- Verified that file creation was denied.
- Dropped all Linux capabilities.
- Verified that all capability sets were empty.
- Configured the RuntimeDefault seccomp profile.
- Verified Seccomp changed from 0 to 2.
- Confirmed that one seccomp filter was active.
- Performed comprehensive security checks.
- Removed the temporary test Pod.
- Verified that all three Nginx Pods were running.

## Kubernetes Pod Security Standards

- Studied Privileged, Baseline and Restricted security standards.
- Studied warn, enforce and audit admission modes.
- Created a dedicated security-lab namespace.
- Configured the warn=restricted policy.
- Practiced server-side dry-run validation.
- Identified four Pod Security violations.
- Verified that warn mode allowed Pod creation.
- Configured the enforce=restricted policy.
- Verified that existing Pods were not automatically removed.
- Verified that unsafe Pod creation was denied by server-side dry-run.
- Created a Pod compliant with the Restricted standard.
- Verified non-root execution and security context settings.
- Verified empty Linux capability sets.
- Verified active seccomp filtering.
- Configured the audit=restricted policy.
- Inspected API Server audit logging configuration.
- Audit logging settings were not detected.
- Removed the temporary namespace and its resources.
- Preserved local YAML manifests for future practice.
- Verified that all three Nginx Pods were running.
