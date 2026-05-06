# MERN AI Task Infra

Kubernetes manifests for staging and production environments for the AI Task Processing Platform.

## Setup Local Kubernetes (k3s/k3d)
If you do not have a cluster, install k3d:
\\\ash
k3d cluster create mycluster -p "8081:80@loadbalancer"
\\\

## Install Argo CD
\\\ash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
\\\

## Access Argo CD Dashboard
\\\ash
# Get the admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | % { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String()) }

# Port forward to access the UI locally
kubectl port-forward svc/argocd-server -n argocd 8080:443
\\\
Visit https://localhost:8080 in your browser. Username is dmin, password is the output from the command above.

## Deploy Application via Argo CD
Once logged in to Argo CD:
1. Click **+ NEW APP**.
2. **Application Name**: i-task-staging
3. **Project**: default
4. **Sync Policy**: Automatic
5. **Repository URL**: (Your github infra repo URL)
6. **Path**: k8s/staging
7. **Cluster URL**: https://kubernetes.default.svc
8. **Namespace**: i-task-staging
9. Click **CREATE**.

Take a screenshot of the Argo CD dashboard showing the synced application components to fulfill the assignment requirement.

