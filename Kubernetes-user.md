# How to give access to Kubernetes to a user 

## Purpose
This method explains how to create a certificate and use it in a config file to be used with Kubectl utility. <br/>
<br/>
Some details: <br/>
* A running Kubernetes cluster is needed (we assume having a single master node)
* Access with an admin account on the master is required
* This methode create a X509 certificate for the user

## Sources

The documentation has been done using: <br/>
https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/ <br/>
https://www.adaltas.com/en/2019/08/07/users-rbac-kubernetes/

## Procedure

### Create a user and its certificate
On the master node add the user and create a private key.

`useradd kevin && cd /home/kevin` <br/>
`openssl genrsa -out kevin.key 2048`  

Create a CSR: <br/>
`openssl req -new -key kevin.key -out kevin.csr -subj "/CN=kevin/O=mygroup"` <br/>
_The "CN" must be the username, the "O" field (optional) is meant to set the groups for the user, add more groups if needed._

Then create the certificate for the user signed by the CA. <br/>
_The CA path is the path for the Kubernetes CA certficate, created in /etc/kubernetes/pki when bootstraping the cluster with Kubeadm. <br/>_

```
openssl x509 -req -in kevin.csr \
-CA /etc/kubernetes/pki/ca.crt \
-CAkey /etc/kubernetes/pki/ca.key \
-CAcreateserial \
-out kevin.crt -days 500
```
_The CA path is the path for the Kubernetes CA certficate, created in /etc/kubernetes/pki when bootstraping the cluster with Kubeadm. <br/>_

### Create the config file

The config file must contain the definition of users, contexts and clusters. <br/>
You can add as many users, contexts or clusters as needed. <br/>
For this example we only use the user that we previously created, one the cluster that we name "development" and the context that we name "dev-admin". <br/>
<br/>

We create a file named "config" and paste the following into it: <br/>
```
apiVersion: v1
kind: Config
preferences: {}

clusters:
- cluster:
  name: development

users:
- name: kevin

contexts:
- context:
  name: dev-admin
```
### Add all the needed information in the config file

First we add the cluster specs into the config file (the certificate must be base64 encoded)
```
kubectl config --kubeconfig=config set-cluster development \
--server=https://192.168.137.30:6443 \
--certificate-authority="$(cat /etc/kubernetes/pki/ca.crt | base64 | tr -d '\n')"
```

Then we set the credentials specifying our user and its certificates
```
kubectl config --kubeconfig=config set-credentials kevin \
--client-certificate=$(cat /home/kevin/.certs/kevin.crt | base64 | tr -d '\n') \
--client-key=$(cat /home/kevin/.certs/kevin.key | base64 | tr -d '\n')
```

Last, we set the context to the config file with the cluster name, the namespace we want to give our user access to and the username
```
kubectl config --kubeconfig=config set-context dev-admin \
--cluster=development \
--namespace=default \
--user=kevin
```

### Modifying config file
Edit the config file with the following and add "-data" to any of the "certificate" fields. <br/>
Otherwise it will look for a certificate path instead of getting the data in the file.<br/>
For now, it is not working to pass the "<...>-certificate-data" argument directly). <br/>
<br/>
As a reference, here is the complete config file: <br/>
```
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUM1ekNDQWMr<trunc...>
    server: https://192.168.137.30:6443
  name: development
contexts:
- context:
    cluster: development
    namespace: default
    user: kevin
  name: dev-admin
current-context: dev-admin
kind: Config
preferences: {}
users:
- name: kevin
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUN0ekNDQV<trunc...>
    client-key-data: LS0tLS1CRUdJTiBSU0EgUFJJVkFURSBLRVktLS0tLQpNSUlFc<trunc...>
```

### Use the config file
The config file is now usable by the user to connect to the cluster. <br/>
Place the config file as is in the user $HOME/.kube directory or pass it as an --kubeconfig=<file> to the kubectl command.

### Create a Cluster role and Cluster role binding to give permissions to the user