## **Step 1 – Install Traefik Ingress Controller**

### In this guide, we will install the Traefik Ingress Controller using Helm. Begin by installing Helm as below:
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ sudo ./get_helm.sh

### Check your version of helm to confirm it was successfully installed:
$ helm version
version.BuildInfo{Version:"v3.10.2", GitCommit:"50f003e5ee8704ec937a756c646870227d7c8b58", GitTreeState:"clean", GoVersion:"go1.18.8"}

### Add the [Traefik Ingress helm repository](https://github.com/traefik/traefik-helm-chart) in your workstation by running the commands below:
$ helm repo add traefik https://helm.traefik.io/traefik

### Update helm charts with the commands given below:
$ helm repo update

### Create a namespace called traefik:
$ kubectl create ns traefik

### install the Traefik Ingress Controller using the helm chart on traefik namespace:
$ helm install traefik traefik/traefik --namespace traefik

### Verify the installation by checking all resources in the namespace:
$ kubectl get all -n traefik

## **Step 2 – Expose Traefik Dashboard**

### Check Traefik service to check its Load balancer IP address:
$ kubectl get svc -l app.kubernetes.io/name=traefik -n traefik

NAME      TYPE           CLUSTER-IP      EXTERNAL-IP    PORT(S)                      AGE
traefik   LoadBalancer   10.233.26.243   192.168.1.34   80:32715/TCP,443:30295/TCP   3h43m

### We can confirm our load balancer IP address is . You can map this in your /etc/hosts file:
$ sudo vim /etc/hosts
dev.sana.com 192.168.1.34

Now that your cluster has an IP address/domain name, you can easily access the Traefik Dashboard and web services. But currently, the service is not available since we do not have any Ingress created.
Now proceed and access the Traefik Dashboard using the http://lb_ip:9000/dashboard/
