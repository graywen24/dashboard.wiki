Welcome to the dashboard wiki!
refer to those link to fix in v1
[https://github.com/kubernetes/dashboard/issues/2954](https://github.com/kubernetes/dashboard/issues/2954)
in v1 the scecret namespace is using kube-system
so follow below steps to fix the cert issue

`$ mkdir certs`

`$ openssl req -nodes -newkey rsa:2048 -keyout certs/dashboard.key -out certs/dashboard.csr -subj "/C=/ST=/L=/O=/OU=/CN=kubernetes-dashboard"`

`$ openssl x509 -req -sha256 -days 365 -in certs/dashboard.csr -signkey certs/dashboard.key -out certs/dashboard.crt `

`$ kubectl create secret generic kubernetes-dashboard-certs --from-file=certs -n kube-system `

`$ kubectl create -f kubernetes-dashboard.yaml`

just have a update here..

 as i am using v2.0 so encountered same issue.

since v2  secret as it has been moved to  namespace "kubernetes-dashboard" from kube-system.
so here is how I solve the issue.
before apply the yaml file

`$ openssl req -nodes -newkey rsa:2048 -keyout certs/dashboard.key -out certs/dashboard.csr -subj "/C=/ST=/L=/O=/OU=/CN=kubernetes-dashboard"`

`$ openssl x509 -req -sha256 -days 365 -in certs/dashboard.csr -signkey certs/dashboard.key -out certs/dashboard.crt`

create the namespace first

`$ kubectl create namespace kubernetes-dashboard`

then create the screct

`$ kubectl create secret generic kubernetes-dashboard-certs --from-file=certs -n kubernetes-dashboard`

then apply the yaml file, even it will show error secret and namespace exist 

`$ kubectl create -f kubernetes-dashboard.yaml`
 serviceaccount/kubernetes-dashboard created

 service/kubernetes-dashboard created

secret/kubernetes-dashboard-csrf created

 secret/kubernetes-dashboard-key-holder created

 configmap/kubernetes-dashboard-settings created

 role.rbac.authorization.k8s.io/kubernetes-dashboard created

 clusterrole.rbac.authorization.k8s.io/kubernetes-dashboard created

 rolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created

 clusterrolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created

 deployment.apps/kubernetes-dashboard created

 service/dashboard-metrics-scraper created

 deployment.apps/dashboard-metrics-scraper created 
 
**Error from server (AlreadyExists): error when creating "kubernetes-dashboard.yaml": namespaces "kubernetes-dashboard" already exists**
**Error from server (AlreadyExists): error when creating "kubernetes-dashboard.yaml": secrets "kubernetes-dashboard-certs" already exists**

## edit service type to NodePort
> 
    kind: Service
    apiVersion: v1
    metadata:
    labels:
      k8s-app: kubernetes-dashboard
    name: kubernetes-dashboard
    namespace: kubernetes-dashboard
    spec:
     type: NodePort   #add here manually
      ports:
      - nodePort: 31630  #hardcode
        port: 443
        targetPort: 8443
     selector:
       k8s-app: kubernetes-dashboard

then apply the yaml file


