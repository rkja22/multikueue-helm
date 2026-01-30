# 🚀 MultiKueue Deployment Guide (Automated)

This repository contains the Helm charts required to set up a **MultiKueue** architecture. The architecture requires manager cluster and set of workers into which the
manager schedules jobs. The manager communicates with the worker via kubeconfig files that is generated and stored as secrets on the manager.

The deployment involves deploying the multi-kueue CRDs and controller on the manager and worker cluster

This deployment is **fully automated**. Instead of manually generating Kubeconfigs, the Manager Chart includes a **Bootstrap Job** that uses **Workload Identity** to:
1. Connect to your Worker Clusters automatically.
2. Generate restricted RBAC credentials dynamically.
3. Create the necessary Secrets in the Manager Cluster.

## Repository Structure

- **`multikueue-manager/`**: The chart for the manager cluster.
- **`multikueue-worker/`**: The chart for the worker clusters.

-----

## 📋 Prerequisites: Infrastructure & Identity

Before installing the charts, you must configure Google Cloud IAM to allow the Manager Cluster to "talk" to the Worker Clusters.

### 1. Create the Google Service Account (GSA)
Create a generic service account in your Google Cloud Project.

```bash
export MANAGER_PROJECT_ID="your-manager-project-id"
export GSA_NAME="multikueue-bootstrapper"

gcloud iam service-accounts create $GSA_NAME \
    --project=$MANAGER_PROJECT_ID \
    --display-name="MultiKueue Cluster Bootstrapper"
````

### 2\. Grant Permissions on Worker Projects

This GSA needs `container.admin` on the **Worker** projects (to generate Kubeconfigs and RBAC).

```bash
export WORKER_PROJECT_ID="your-worker-project-id"
export GSA_EMAIL="$GSA_NAME@$MANAGER_PROJECT_ID.iam.gserviceaccount.com"

gcloud projects add-iam-policy-binding $WORKER_PROJECT_ID \
    --member "serviceAccount:$GSA_EMAIL" \
    --role "roles/container.admin"
```

### 3\. Bind Workload Identity (Manager Project)

Allow the Kubernetes Service Account (which the Helm chart will create) to impersonate the GSA.

```bash
# The chart creates a KSA named 'kubeconfig-generator-sa' in 'kueue-system'
gcloud iam service-accounts add-iam-policy-binding $GSA_EMAIL \
    --role roles/iam.workloadIdentityUser \
    --member "serviceAccount:$MANAGER_PROJECT_ID.svc.id.goog[kueue-system/kubeconfig-generator-sa]"
```

-----

## 🛠️ Helm Chart Management

### Packaging a Chart

To create a distributable `.tgz` package of a chart, navigate to its directory and use `helm package`.

```bash
# Example for the manager chart
cd multikueue-manager
helm package .
```
This will create a file like multikueue-manager-0.1.0.tgz

```bash
# Example for the manager chart
cd multikueue-worker
helm package .
```
This will create a file like multikueue-worker-0.1.0.tgz

-----

## 📦 Deployment Steps

### Phase 1: Deploy to Worker Cluster(s)

For each worker cluster, you need to install the `multikueue-worker` chart. This chart installs the Kueue agent and prepares the cluster to be managed.

1.  **Switch your `kubectl` context** to the target worker cluster.


2.  **Install the charts:**
    ```bash
    helm install kueue oci://registry.k8s.io/kueue/charts/kueue   --version 0.15.3   --namespace kueue-system -f multikueue-worker/kueue-values.yaml   --wait --timeout 300s

    helm install worker-kueue multikueue-worker/ --namespace kueue-system   --wait --timeout 300s
    ```
Repeat these steps for all worker clusters.

2.  **Upgrading the charts:**
```bash

curl -L https://github.com/kubernetes-sigs/kueue/releases/download/v0.16.0/manifests.yaml   | yq 'select(.kind == "CustomResourceDefinition")'   | kubectl apply --server-side -f - --force-conflicts

helm upgrade --install kueue oci://registry.k8s.io/kueue/charts/kueue   --version 0.16.0   --namespace kueue-system -f multikueue-worker/kueue-values.yaml   --wait --atomic --timeout 300s

helm upgrade --install worker-kueue multikueue-worker/ --namespace kueue-system  --wait --atomic --timeout 300s
```

### Phase 2: Deploy to Manager Cluster

-----

The manager cluster orchestrates workloads across the workers. Its setup is more involved as it needs to know how to connect to the workers.

1.  **Switch your `kubectl` context** to the manager cluster.

2.  **Configure the Manager:**
    Open the `values.yaml` file for the manager chart:
    ```
    helm/multikueue-manager/values.yaml
    ```
    Update it with the GSA you created and the details of your worker clusters.

```yaml
# helm/multikueue-manager/values.yaml

serviceAccount:
  # The GSA created in Prereq Step 1
  gcpServiceAccount: "multikueue-bootstrapper@your-manager-project.iam.gserviceaccount.com"

workers:
  - name: "worker-1" # Name of the worker cluster as appears on the Google Cloud Console
    # Location can be a zone (e.g., "us-central1-a") or a region (e.g., "us-central1")
    location: "us-central1-a"
    projectId: "worker-project-1"
  - name: "worker-2"
    location: "us-east1"
    projectId: "worker-project-2"
```

**2. Install the Manager Chart:**
Deploy the chart. This triggers the automation job immediately.

```bash
helm install kueue oci://registry.k8s.io/kueue/charts/kueue   --version 0.15.3   --namespace kueue-system  -f multikueue-manager/kueue-values.yaml   --wait --timeout 300s

helm install manager-kueue multikueue-manager   --namespace kueue-system   --wait --timeout 300s
```

2.  **Upgrading the charts:**
```bash

curl -L https://github.com/kubernetes-sigs/kueue/releases/download/v0.16.0/manifests.yaml   | yq 'select(.kind == "CustomResourceDefinition")'   | kubectl apply --server-side -f - --force-conflicts

helm upgrade --install kueue oci://registry.k8s.io/kueue/charts/kueue   --version 0.16.0   --namespace kueue-system -f multikueue-manager/kueue-values.yaml   --wait --atomic --timeout 300s

helm upgrade --install manager-kueue multikueue-manager/ --namespace kueue-system  --wait --atomic --timeout 300s
```

-----

## 🔍 Verification

After installation, you can verify that the manager has successfully connected to the workers.

1.  **Check the Bootstrap Job Logs:**
    The job `manager-kueue-kubeconfig-generator` is responsible for connecting to workers. Check its logs:
    ```bash
    kubectl logs -l job-name=manager-kueue-kubeconfig-generator -n kueue-system
    ```
    You should see output indicating it is processing each worker cluster.

2.  **Check for Kubeconfig Secrets:**
    The bootstrap job creates a secret for each worker cluster.
    ```bash
    kubectl get secrets -n kueue-system | grep multikueue-kubeconfig
    # Expected output:
    # multikueue-kubeconfig-worker-1   Opaque   1      2m
    # multikueue-kubeconfig-worker-2   Opaque   1      2m
    ```

3.  **Check `MultiKueueCluster` Status:**
    Verify that the custom resources for the clusters are active. It should show status as "True" for all the worker clusters
    ```bash
    kubectl get multikueueclusters
    ```





