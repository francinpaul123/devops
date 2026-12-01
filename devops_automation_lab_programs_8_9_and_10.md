# DevOps Automation Lab (MCA262IA) — Programs 8, 9, and 10
**Department of MCA, RVCE**

---

## Program 8: Create Kubernetes Pods using YAML Descriptors

### Description
Demonstrates how to create and manage Kubernetes Pods using declarative YAML descriptor files instead of imperative commands. A Pod is the smallest deployable unit in Kubernetes that can run one or more containers.

### Project Structure
```text
Program-8/
├── nodejs-configmap.yaml
├── nodejs-pod.yaml
└── server.js
```

### Step 1: Write a Node.js app (`server.js`)
```javascript
const http = require("http");
const port = 3000;

const server = http.createServer((req, res) => {
  res.end("Hello from Node.js running inside Kubernetes!");
});

server.listen(port, () => {
  console.log(`Server running at port ${port}`);
});
```

### Step 2: Create a ConfigMap for the code (`nodejs-configmap.yaml`)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nodejs-app-config
data:
  server.js: |
    const http = require("http");
    const port = 3000;

    const server = http.createServer((req, res) => {
      res.end("Hello from Node.js running inside Kubernetes!");
    });

    server.listen(port, () => {
      console.log(`Server running at port ${port}`);
    });
```

### Step 3: Create the Pod YAML using Node.js as a base image (`nodejs-pod.yaml`)
*(Note: The Pod name is set to `nodejs-pod` so it matches the `kubectl port-forward` command in Step 6, and `configMap.name` matches `nodejs-app-config` from Step 2.)*

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nodejs-pod
  labels:
    app: nodejs
spec:
  containers:
    - name: nodejs
      image: node:18
      imagePullPolicy: IfNotPresent
      command: ["node", "/usr/src/app/server.js"]
      volumeMounts:
        - name: app-code
          mountPath: /usr/src/app
      ports:
        - containerPort: 3000
  volumes:
    - name: app-code
      configMap:
        name: nodejs-app-config
```

### Steps 4–9: Apply, Verify, Access, and Clean Up
```bash
# Step 4: Apply the YAML files
kubectl apply -f nodejs-configmap.yaml
kubectl apply -f nodejs-pod.yaml

# Step 5: Check pod status
kubectl get pods

# Step 6: Access the Node.js app via port forwarding
kubectl port-forward pod/nodejs-pod 3000:3000

# Step 7: Check output in browser at:
# http://localhost:3000

# Step 8: Delete all Pods
kubectl delete pods --all

# Step 9: Delete all Services
kubectl delete svc --all
```

---

## Program 9: Organize Kubernetes Pods Using Labels and Namespaces

### Description
Demonstrates how to organize and manage Kubernetes Pods using labels and namespaces. Namespaces logically separate environments such as development (`dev`) and production (`prod`), while labels categorize Pods based on their role or type (`frontend` and `backend`).

### Project Structure
```text
Program-9/
├── namespaces.yaml
└── pods.yaml
```

### Step 1: Create a File for Namespaces (`namespaces.yaml`)
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
```

### Step 2: Create a File for Pods (`pods.yaml`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  namespace: dev
  labels:
    app: frontend
    env: dev
spec:
  containers:
    - name: frontend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  namespace: dev
  labels:
    app: backend
    env: dev
spec:
  containers:
    - name: backend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend-pod
  namespace: prod
  labels:
    app: frontend
    env: prod
spec:
  containers:
    - name: frontend
      image: nginx
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: backend-pod
  namespace: prod
  labels:
    app: backend
    env: prod
spec:
  containers:
    - name: backend
      image: nginx
      ports:
        - containerPort: 80
```

### Steps 3–8: Apply, Verify by Namespace, and Filter by Label
```bash
# Apply the Namespaces & Pod YAML files
kubectl apply -f namespaces.yaml
kubectl apply -f pods.yaml

# Verify Pods by Namespace
kubectl get pods -n dev
kubectl get pods -n prod

# Check Pod status (default namespace)
kubectl get pods

# Filter Pods by Label:
# List all frontend pods in dev namespace
kubectl get pods -n dev -l app=frontend

# List all backend pods in prod namespace
kubectl get pods -n prod -l app=backend
```

---

## Program 10: Demonstrate Kubernetes Dashboard and CLI for Cluster Monitoring

### Description
Demonstrates how to monitor and manage a Kubernetes cluster using both the Kubernetes Dashboard (Web UI) and the Kubernetes Command Line Interface (`kubectl`).

### Project Structure
```text
Program-10/
├── deployment.yaml
└── service.yaml
```

### Steps 1 & 2: Start Minikube and Enable Kubernetes Dashboard
```bash
# Step 1: Initiate Minikube allocating specific CPUs and memory
minikube start --cpus=2 --memory=4096

# Step 2: Enable and open Kubernetes Dashboard in the default browser
minikube dashboard
```

### Step 3: Create a Deployment File (`deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### Step 4: Create a Service File (`service.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
```

### Steps 5–12: Apply, Monitor via CLI, Access via Minikube, and Clean Up
```bash
# Step 5: Apply Resources
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Step 6: Monitor Pods via CLI
kubectl get pods

# Step 7: Check Nodes
kubectl get nodes

# Step 8: Check Services
kubectl get svc

# Step 9: Check Pod Logs
kubectl logs <pod-name>

# Step 10: Describe Pods
kubectl describe pod <pod-name>

# Step 11: Access the Application via Minikube & view in browser
minikube service nginx-service

# Step 12: Clean-up process
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```