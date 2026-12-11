# k8s-self-healing-observability

Self-Healing Kubernetes Cluster & Observability Stack

A cloud-native infrastructure and DevOps project demonstrating automated container orchestration, self-healing workloads, horizontal pod autoscaling, zero-trust network policies, and Grafana observability on Kubernetes.

Architecture & Core Features

• Self-Healing Workload (app-stack.yaml): Multi-replica nginx:alpine Deployment configured with HTTP Liveness Probes (/, port 80) so Kubernetes automatically detects unhealthy or terminated pods and spins up healthy replacements within seconds.
• Horizontal Pod Autoscaler (app-stack.yaml): Automatically scales pod replicas between 2 and 5 whenever average CPU utilization exceeds 50% via metrics-server.
• Zero-Trust Security (network-policy.yaml): Kubernetes NetworkPolicy (restrict-web-traffic) isolating application pods and restricting ingress traffic strictly to TCP port 80.
• Cluster Observability: Deployed Prometheus and Grafana (kube-prometheus-stack / standalone Grafana) to visualize real-time cluster and container telemetry.

Tech Stack

• Containerization & Orchestration: Docker, Kubernetes (Minikube), kubectl, Helm
• Monitoring & Visualization: Prometheus, Grafana, Kubernetes Metrics Server
• Infrastructure as Code: Declarative Kubernetes YAML manifests


Quick Start / How to Reproduce

1. Start Minikube & enable metrics:bash
minikube start --driver=docker --cpus=2 --memory=3072
minikube addons enable metrics-server
Use code with caution.
2. Deploy the application stack, autoscaler & network policy:bash
kubectl apply -f app-stack.yaml
kubectl apply -f network-policy.yaml
Use code with caution.
3. Verify self-healing recovery:bash
kubectl delete pod -l app=cloud-web --wait=false
kubectl get pods
Use code with caution.

Proof of Execution


1. Automated Self-Healing Pod Recovery

Deleting an active pod triggers Kubernetes to immediately provision a replacement replica to maintain the desired state (replicas: 2).

2. Active Cluster & Monitoring Workloads

All application replicas and Prometheus/Grafana monitoring components running in the cluster.

3. Grafana Observability Dashboard

Live Grafana visualization interface connected to the cluster.
