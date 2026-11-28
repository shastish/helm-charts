# Four application Helm charts

The charts work independently and deploy the official NGINX and Apache Tomcat container images. Each chart creates a Deployment and a ClusterIP Service on Linux Kubernetes node.

| Chart | Default image | Port |
| --- | --- | --- |
| `charts/nginx` | `docker.io/library/nginx:stable-alpine` | 80 |
| `charts/tomcat` | `docker.io/library/tomcat:10.1-jre21-temurin-noble` | 8080 |
| `charts/apache` | `docker.io/library/httpd:2.4.62-alpine` | 80 |
| `charts/redis` | `docker.io/library/redis:7.4.1-alpine` | 6379 |

## Deploy to EKS

Point your Kubernetes context at your EKS cluster. The commands below use the `jenkins-apps` namespace. Create that namespace from an administrator account if needed. Run these as one-time installations or repeat them to upgrade an existing Helm release.

```bash
helm upgrade --install nginx ./charts/nginx --namespace jenkins-apps --wait --timeout 5m
helm upgrade --install tomcat ./charts/tomcat --namespace jenkins-apps --wait --timeout 5m
helm upgrade --install apache ./charts/apache --namespace jenkins-apps --wait --timeout 5m
helm upgrade --install redis ./charts/redis --namespace jenkins-apps --wait --timeout 5m
kubectl -n jenkins-apps get deployments,services
```

If a Deployment or Service with a matching release name already exists from another deployment workflow, choose a different Helm release name such as `nginx-helm`. Follow your normal ownership migration process if Helm needs to manage the existing workload.

## Check the services

Run each port-forward in its own terminal.

```bash
kubectl -n jenkins-apps port-forward service/nginx 8081:80
kubectl -n jenkins-apps port-forward service/tomcat 8082:8080
kubectl -n jenkins-apps port-forward service/apache 8083:80
kubectl -n jenkins-apps port-forward service/redis 6380:6379
```

Open `http://localhost:8081/` for the NGINX welcome page. A fresh Tomcat image returns HTTP 404 at `http://localhost:8082/` until you deploy a web application. The Tomcat chart uses TCP probes to check that the server is listening. [Official Tomcat image documentation](https://hub.docker.com/_/tomcat)

## Deploy a different image

Override the image repository and tag in a values file or at install time. The example assumes your custom Tomcat image already contains your WAR under Tomcat's `webapps` directory.

```bash
helm upgrade --install tomcat ./charts/tomcat --namespace jenkins-apps --wait --timeout 5m \
  --set image.repository=registry.example.com/my-tomcat \
  --set-string image.tag=1.0.0
```

Set `image.digest` to a digest such as `sha256:...` to pin the image. Edit `values.yaml` or provide a custom values file to set replicas, resource requests, probes, service ports, or registry pull secrets. Provide `containerPort` if your image listens on a different port.

## Verify the charts locally

```bash
helm lint ./charts/nginx ./charts/tomcat ./charts/apache ./charts/redis --strict
helm template nginx ./charts/nginx --namespace jenkins-apps
helm template tomcat ./charts/tomcat --namespace jenkins-apps
helm template apache ./charts/apache --namespace jenkins-apps
helm template redis ./charts/redis --namespace jenkins-apps
```

## Jenkins and EKS configuration

The Jenkins agent must provide Helm, kubectl, and AWS CLI on `PATH`, plus AWS credentials that may call `eks:DescribeCluster` and the Kubernetes access needed to deploy workloads.

In Jenkins, configure the `linux-ec2` label and add AWS credentials to the pipeline environment or to an AWS credentials provider. The `jenkins-apps` namespace must already exist; create it with an administrator account before running the pipeline. The Jenkins identity needs permission to manage Deployments and Services and to read Pods and Events in that namespace.

```bash
aws eks update-kubeconfig --region ap-southeast-2 --name eks-helm-deploy
```

Map the AWS identity in the EKS `aws-auth` ConfigMap or an EKS access entry. The pipeline renders each chart with `helm template` and applies the manifests with `kubectl`; it does not create the namespace or store Helm release history. It deploys `nginx`, `tomcat`, `apache`, and `redis`.
