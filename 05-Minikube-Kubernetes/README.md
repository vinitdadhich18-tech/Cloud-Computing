# Minikube and Kubernetes Setup

## Objective

To install Minikube on Windows, start a local Kubernetes cluster using Docker Desktop as the driver, and configure kubectl for Kubernetes cluster management.

## Technologies and Tools Used

- Minikube
- Kubernetes
- kubectl
- Docker Desktop
- Windows PowerShell
- Windows Package Manager (winget)

## Implementation

### 1. Minikube Installation

Installed Minikube using Windows Package Manager:

```powershell
winget install Kubernetes.minikube
```

### 2. Minikube Executable Setup

Created a directory and downloaded the Minikube executable:

```powershell
New-Item -Path 'c:\' -Name 'minikube' -ItemType Directory -Force
```

Added the Minikube directory to the system PATH.

### 3. Version Verification

Checked the installed Minikube version:

```powershell
minikube version
```

**Installed Version:** v1.39.0

### 4. Kubernetes Cluster Initialization

Started the local Kubernetes cluster:

```powershell
minikube start
```

Docker Desktop was automatically selected as the driver.

### 5. Cluster Status Verification

Checked the cluster status:

```powershell
minikube status
```

The following components were reported as running:

- Host
- Kubelet
- API Server
- Kubeconfig

### 6. kubectl Installation Verification

Checked the kubectl client version:

```powershell
kubectl version --client
```

**Installed Client Version:** v1.36.1

Also checked detailed version information:

```powershell
kubectl version --client --output=yaml
```

## Result

Successfully installed Minikube, initialized a local Kubernetes cluster using Docker Desktop, and verified the kubectl client installation.

## Learning Outcomes

- Understanding Minikube and Kubernetes.
- Installing Minikube on Windows.
- Using Docker Desktop as the Minikube driver.
- Starting and checking a local Kubernetes cluster.
- Understanding kubectl.
- Verifying Kubernetes installation and configuration.

## Conclusion

Successfully configured a local Kubernetes environment using Minikube and Docker Desktop. The environment is ready for further Kubernetes practical exercises and application deployment.