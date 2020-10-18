😄  minikube v1.13.1 on Ubuntu 20.04  
✨  Using the docker driver based on existing profile  
👍  Starting control plane node minikube in cluster minikube  
🚜  Pulling base image ...  
🤷  docker "minikube" container is missing, will recreate.  
🔥  Creating docker container (CPUs=2, Memory=2200MB) ...  
🐳  Preparing Kubernetes v1.19.2 on Docker 19.03.8 ...  
🤦  Unable to restart cluster, will reset it: apiserver health: controlPlane never updated to v1.19.2  
🔎  Verifying Kubernetes components...  
❗  Enabling 'default-storageclass' returned an error: running callbacks: [Error making standard the default storage class: Error listing StorageClasses: Get "https://172.17.0.3:8443/apis/storage.k8s.io/v1/storageclasses": x509: certificate is valid for 172.17.0.2, 10.96.0.1, 127.0.0.1, 10.0.0.1, not 172.17.0.3]  
❗  Enabling 'storage-provisioner' returned an error: running callbacks: [sudo KUBECONFIG=/var/lib/minikube/kubeconfig /var/lib/minikube/binaries/v1.19.2/kubectl apply -f /etc/kubernetes/addons/storage-provisioner.yaml: Process exited with status 1
stdout:  
serviceaccount/storage-provisioner unchanged  
clusterrolebinding.rbac.authorization.k8s.io/storage-provisioner unchanged  
role.rbac.authorization.k8s.io/system:persistent-volume-provisioner unchanged  
rolebinding.rbac.authorization.k8s.io/system:persistent-volume-provisioner unchanged  
endpoints/k8s.io-minikube-hostpath unchanged  

stderr:  
Error from server (ServerTimeout): error when creating "/etc/kubernetes/addons/storage-provisioner.yaml": No API token found for service account "storage-provisioner", retry after the token is automatically created and added to the service account
]  
🌟  Enabled addons: default-storageclass, storage-provisioner  

❌  Exiting due to GUEST_START: wait 6m0s for node: wait for healthy API server: controlPlane never updated to v1.19.2  

😿  If the above advice does not help, please let us know:   
👉  https://github.com/kubernetes/minikube/issues/new/choose  
