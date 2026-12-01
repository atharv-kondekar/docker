# 🐳 Containerization Lab – Docker & Kubernetes

![Docker](https://img.shields.io/badge/Docker-Containerization-blue?logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![Python](https://img.shields.io/badge/Python-3.10-yellow?logo=python)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-orange?logo=ubuntu)

This repository contains practical implementations of Docker and Kubernetes concepts as part of the Containerization Lab. It covers Docker installation, image and container management, Python and Machine Learning application containerization, Docker volumes, networking, Docker Compose, and Kubernetes resource management.

## 📌 Table of Contents

1. [Experiment 1 – Installation and Configuration of Docker](#-experiment-1--installation-and-configuration-of-docker)
2. [Experiment 2 – Docker Images and Container Management](#-experiment-2--docker-images-and-container-management)
3. [Experiment 3 – Python Application Containerization](#-experiment-3--containerization-of-a-python-application-using-docker)
4. [Experiment 4 – Docker Volumes](#-experiment-4--docker-volumes-for-persistent-storage)
5. [Experiment 5 – Docker Networking](#-experiment-5--docker-container-networking)
6. [Experiment 6 – Docker Compose](#-experiment-6--docker-compose-for-multi-container-applications)
7. [Experiment 7 – Machine Learning Model Containerization](#-experiment-7--containerization-of-a-machine-learning-model)
8. [Experiment 8 – Introduction to Kubernetes](#-experiment-8--introduction-to-kubernetes)
9. [Experiment 9 – Kubernetes ConfigMaps and Secrets](#-experiment-9--kubernetes-configmaps-and-secrets)

## 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu | Operating System |
| Docker | Containerization |
| Docker Compose | Multi-container management |
| Python 3.10 | Application development |
| Scikit-learn | Machine Learning |
| Joblib | Model serialization |
| Kubernetes | Container orchestration |
| Minikube | Local Kubernetes cluster |
| kubectl | Kubernetes command-line tool |
| YAML | Configuration files |

---

# 🧪 Experiment 1 – Installation and Configuration of Docker

### Aim
To install and configure Docker on Ubuntu and verify its successful installation.

### Commands

**1. Update Ubuntu**
```bash
sudo apt update
```

**2. Install Docker**
```bash
sudo apt install docker.io -y
```

**3. Start Docker service**
```bash
sudo systemctl start docker
```

**4. Enable Docker on startup**
```bash
sudo systemctl enable docker
```

**5. Check Docker status**
```bash
sudo systemctl status docker
```

**6. Check Docker version**
```bash
docker --version
```

**7. Test Docker installation**
```bash
sudo docker run hello-world
```

### Result
Successfully installed and configured Docker on Ubuntu and verified its installation using the Hello World container.

---

# 🧪 Experiment 2 – Docker Images and Container Management

### Aim
To download Docker images and perform container management operations.

### Commands

**1. Download Ubuntu image**
```bash
sudo docker pull ubuntu
```

**2. Display Docker images**
```bash
sudo docker images
```

**3. Create and run container interactively**
```bash
sudo docker run -it ubuntu bash
```

Inside the Ubuntu container:

```bash
cat /etc/os-release
```

Exit the container:

```bash
exit
```

**4. List running containers**
```bash
sudo docker ps
```

**5. List all containers**
```bash
sudo docker ps -a
```

**6. Start a stopped container**
```bash
sudo docker start container_name
```

**7. Stop a container**
```bash
sudo docker stop container_name
```

**8. Remove a container**
```bash
sudo docker rm container_name
```

**9. Remove Ubuntu image**
```bash
sudo docker rmi ubuntu
```

### Result
Successfully performed Docker image downloading and container creation, execution, listing, starting, stopping, and removal operations.

---

# 🧪 Experiment 3 – Containerization of a Python Application Using Docker

### Aim
To create a Python application and containerize it using Docker.

### Step 1: Create Project Directory

```bash
mkdir pythonapp
cd pythonapp
```

### Step 2: Create Python File

```bash
nano app.py
```

**Code for `app.py`**

```python
print("Hello from Docker Container!")
print("Python application is running.")
```

### Step 3: Create Dockerfile

```bash
nano Dockerfile
```

**Code for `Dockerfile`**

```dockerfile
FROM python:3.10

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
```

### Step 4: Build Docker Image

```bash
sudo docker build -t pythonapp .
```

### Step 5: Check Docker Image

```bash
sudo docker images
```

### Step 6: Run Container

```bash
sudo docker run pythonapp
```

### Result
Successfully created a Docker image for a Python application and executed it inside a Docker container.

---

# 🧪 Experiment 4 – Docker Volumes for Persistent Storage

### Aim
To understand Docker volumes and implement persistent storage for containers.

### Step 1: Create Docker Volume

```bash
sudo docker volume create myvolume
```

### Step 2: List Volumes

```bash
sudo docker volume ls
```

### Step 3: Inspect Volume

```bash
sudo docker volume inspect myvolume
```

### Step 4: Run Ubuntu Container with Volume

```bash
sudo docker run -it --name volcontainer -v myvolume:/data ubuntu bash
```

Inside the container:

```bash
cd /data

echo "This is persistent data" > file.txt

cat file.txt

exit
```

### Step 5: Remove Container

```bash
sudo docker rm volcontainer
```

### Step 6: Create a New Container Using the Same Volume

```bash
sudo docker run -it -v myvolume:/data ubuntu bash
```

Inside the new container:

```bash
cd /data

cat file.txt

exit
```

The file remains available even after removing the original container because Docker volumes store data independently of containers.

### Step 7: Remove Volume (Optional Cleanup)

```bash
sudo docker volume rm myvolume
```

### Result
Successfully implemented Docker volumes and verified persistent data storage across multiple containers.

---

# 🧪 Experiment 5 – Docker Container Networking

### Aim
To create a custom Docker network and establish communication between multiple containers.

### Step 1: List Docker Networks

```bash
sudo docker network ls
```

### Step 2: Create Custom Network

```bash
sudo docker network create mynetwork
```

### Step 3: Run First Container

```bash
sudo docker run -dit --name c1 --network mynetwork ubuntu bash
```

### Step 4: Run Second Container

```bash
sudo docker run -dit --name c2 --network mynetwork ubuntu bash
```

### Step 5: Check Running Containers

```bash
sudo docker ps
```

### Step 6: Test Communication Between Containers

```bash
sudo docker exec c1 getent hosts c2
```

This command resolves the IP address of container `c2` from container `c1`.

### Step 7: Inspect Network

```bash
sudo docker network inspect mynetwork
```

### Step 8: Disconnect Container (Optional)

```bash
sudo docker network disconnect mynetwork c1
```

### Step 9: Remove Containers and Network

```bash
sudo docker rm -f c1 c2
```

```bash
sudo docker network rm mynetwork
```

### Result
Successfully created a custom Docker network and verified communication between containers using Docker's internal DNS.

---

# 🧪 Experiment 6 – Docker Compose for Multi-Container Applications

### Aim
To deploy and manage multiple containers using Docker Compose.

### Step 1: Create Project Directory

```bash
mkdir composeapp
cd composeapp
```

### Step 2: Create Compose File

```bash
nano compose.yaml
```

**Code for `compose.yaml`**

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"

  redis:
    image: redis
```

### Step 3: Start Services

```bash
sudo docker compose up -d
```

### Step 4: List Running Services

```bash
sudo docker compose ps
```

### Step 5: View Logs

```bash
sudo docker compose logs
```

### Step 6: View Live Logs

```bash
sudo docker compose logs -f
```

Press `Ctrl + C` to stop following the logs.

### Step 7: Restart Services

```bash
sudo docker compose restart
```

### Step 8: Stop and Remove Services

```bash
sudo docker compose down
```

### Step 9: Start with Build

```bash
sudo docker compose up --build
```

### Step 10: Access Web Application

Open the following URL in your browser:

```text
http://localhost:8080
```

### Result
Successfully deployed and managed multiple services, including Nginx and Redis, using Docker Compose.

---

# 🧪 Experiment 7 – Containerization of a Machine Learning Model

### Aim
To train a Machine Learning model, save it, and execute predictions through a Python application inside a Docker container.

### Step 1: Create Project Directory

```bash
mkdir mlapp
cd mlapp
```

### Step 2: Create Training File

```bash
nano train.py
```

**Code for `train.py`**

```python
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier
import joblib

# Load Iris dataset
iris = load_iris()

X = iris.data
y = iris.target

# Train Decision Tree model
model = DecisionTreeClassifier()
model.fit(X, y)

# Save trained model
joblib.dump(model, "model.pkl")

print("Model trained and saved.")
```

### Step 3: Install Required Libraries and Train Model

```bash
pip install scikit-learn joblib
```

```bash
python3 train.py
```

This generates the `model.pkl` file.

### Step 4: Create Prediction File

```bash
nano app.py
```

**Code for `app.py`**

```python
import joblib

# Load trained model
model = joblib.load("model.pkl")

# Predict Iris flower class
prediction = model.predict([[5.1, 3.5, 1.4, 0.2]])

print("Predicted class:", prediction[0])
```

### Step 5: Create Dockerfile

```bash
nano Dockerfile
```

**Code for `Dockerfile`**

```dockerfile
FROM python:3.10

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY model.pkl .
COPY app.py .

CMD ["python", "app.py"]
```

### Step 6: Create requirements.txt

```bash
nano requirements.txt
```

**Code for `requirements.txt`**

```text
scikit-learn
joblib
```

### Step 7: Build Docker Image

```bash
sudo docker build -t mlapp .
```

### Step 8: Run Machine Learning Application

```bash
sudo docker run mlapp
```

### Result
Successfully trained a Decision Tree Machine Learning model using the Iris dataset, saved it using Joblib, and executed predictions inside a Docker container.

---

# 🧪 Experiment 8 – Introduction to Kubernetes

### Aim
To understand Kubernetes fundamentals and deploy an application using Minikube and kubectl.

### Step 1: Check kubectl Version

```bash
kubectl version --client
```

### Step 2: Start Minikube Cluster

```bash
minikube start
```

### Step 3: Check Cluster Information

```bash
kubectl cluster-info
```

### Step 4: Check Kubernetes Nodes

```bash
kubectl get nodes
```

### Step 5: Create a Deployment

```bash
kubectl create deployment myapp --image=nginx
```

### Step 6: Check Deployments

```bash
kubectl get deployments
```

### Step 7: Check Pods

```bash
kubectl get pods
```

### Step 8: Describe Pod

```bash
kubectl describe pod podname
```

Replace `podname` with the actual Pod name displayed by `kubectl get pods`.

### Step 9: Expose Deployment

```bash
kubectl expose deployment myapp --port=80 --type=NodePort
```

### Step 10: Check Services

```bash
kubectl get services
```

### Step 11: Access Application Using Minikube

```bash
minikube service myapp
```

### Step 12: Delete Deployment and Service

```bash
kubectl delete deployment myapp
```

```bash
kubectl delete service myapp
```

### Result
Successfully deployed an Nginx application on a local Kubernetes cluster and managed its deployment, Pods, and services.

---

# 🧪 Experiment 9 – Kubernetes ConfigMaps and Secrets

### Aim
To manage application configuration data and sensitive information using Kubernetes ConfigMaps and Secrets.

## Part A – ConfigMap

### Step 1: Create ConfigMap Using Command

```bash
kubectl create configmap app-config --from-literal=APP_ENV=production
```

### Step 2: List ConfigMaps

```bash
kubectl get configmaps
```

### Step 3: Describe ConfigMap

```bash
kubectl describe configmap app-config
```

### Step 4: Create ConfigMap YAML File

```bash
nano configmap.yaml
```

**Code for `configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_ENV: production
  APP_NAME: myapp
```

### Step 5: Apply ConfigMap YAML

```bash
kubectl apply -f configmap.yaml
```

## Part B – Secret

### Step 6: Create Secret Using Command

```bash
kubectl create secret generic app-secret --from-literal=password=12345
```

### Step 7: List Secrets

```bash
kubectl get secrets
```

### Step 8: Describe Secret

```bash
kubectl describe secret app-secret
```

### Step 9: Create Secret YAML File

```bash
nano secret.yaml
```

**Code for `secret.yaml`**

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: app-secret

type: Opaque

stringData:
  password: 12345
```

### Step 10: Apply Secret YAML

```bash
kubectl apply -f secret.yaml
```

## Part C – Use ConfigMap and Secret in a Pod

### Step 11: Create Pod YAML File

```bash
nano pod.yaml
```

**Code for `pod.yaml`**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: config-pod

spec:
  containers:
    - name: app
      image: nginx

      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV

        - name: PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secret
              key: password
```

### Step 12: Create Pod

```bash
kubectl apply -f pod.yaml
```

### Step 13: Check Pod

```bash
kubectl get pods
```

### Step 14: Check Environment Variables Inside Pod

```bash
kubectl exec config-pod -- printenv
```

### Step 15: Delete Resources

```bash
kubectl delete -f pod.yaml
```

```bash
kubectl delete -f configmap.yaml
```

```bash
kubectl delete -f secret.yaml
```

> **Note:** Kubernetes Secrets are not automatically encrypted just because they are stored as Secrets. Apply appropriate access controls and encryption at rest.

### Result
Successfully created and managed Kubernetes ConfigMaps and Secrets and injected configuration values into a Pod using environment variables.

---

# 🎯 Learning Outcomes

After completing these experiments, I gained practical knowledge of:

- Installing and configuring Docker on Ubuntu.
- Understanding Docker images and containers.
- Creating custom Docker images using Dockerfiles.
- Containerizing Python applications.
- Implementing persistent storage using Docker volumes.
- Establishing communication between containers using Docker networking.
- Managing multi-container applications using Docker Compose.
- Containerizing Machine Learning models.
- Understanding Kubernetes architecture and deployments.
- Creating and managing Kubernetes Pods, Services, and Deployments.
- Managing application configurations using ConfigMaps and Secrets.

---

## 👨‍💻 Author

**Atharv Kondekar**

B.Tech – Computer Science Engineering (AI & ML)

GitHub: [Atharv Kondekar](https://github.com/atharv-kondekar)

---

⭐ If you find this repository useful, feel free to star it!
