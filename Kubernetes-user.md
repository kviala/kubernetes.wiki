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

Create the CSR: <br/>
`openssl req -new -key kevin.key -out kevin.csr -subj "/CN=kevin/O=mygroup"`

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
### Add all the needed information in the config file.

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

Last we set the context to the config file with the cluster name, the namespace we want to give our user access to and the user itself
```
kubectl config --kubeconfig=config set-context dev-admin \
--cluster=development \
--namespace=default \
--user=kevin
```