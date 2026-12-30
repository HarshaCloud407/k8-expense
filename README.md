# Kubernetes HPA – Metrics Server Installation.
Prerequisites.
1.Metrics Server: Must be installed to collect CPU and memory utilization metrics.
2.Resource Requests and Limits: Define CPU and memory resources inside the container specification so HPA can calculate utilization.

Step 1: Delete Old Metrics Server.
```
kubectl delete -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.8.1/components.yaml
kubectl get deployment,service,serviceaccount -n kube-system \| grep metrics-server
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl delete apiservice v1beta1.metrics.k8s.io
```
Step 2: Install Fresh Metrics Server v0.8.1.
```
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.8.1/components.yaml
```
Step 3: Fix Kubelet TLS Verification.
```
kubectl patch deployment metrics-server -n kube-system \
--type=json \
-p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```
Step 4: Verify Metrics Server Deployment.
```
kubectl rollout status deployment/metrics-server -n kube-system
kubectl get pods -n kube-system \| grep metrics-server
```
Step 5: Verify Service and API Endpoints.
```
kubectl get svc metrics-server -n kube-system
kubectl get endpoints metrics-server -n kube-system
```
Step 6: Test CPU and Memory Utilization.
```
kubectl top nodes
```
Git-Clone.
```
git clone https://github.com/HarshaCloud407/k8-expense.git
```
Apache-Bench Installation In Ubuntu.
```
sudo apt get update
sudo apt install apache2-utils -y
ab -v
```
ab -n 5000 -c 100 -s 120 http://a5594b6e65b674c5ca4f6cd7bfdd6ee2-294039096.ap-southeast-2.elb.amazonaws.com:80/
```
ab – Apache Benchmark tool.
-n -Number of Request
-c -users count.
-s -timer to traffic.
