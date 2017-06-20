**Find kubernetes pods in system namespace, kube-system and sort them by pod IP**
`kubectl get po -n kube-system -o wide --sort-by={status.podIP}`

Finding:
In kube-system, listing all pods by IP to observe what node they are running, I observed that some pods namely

* kube-proxy-ip-172-20-59-185.ap-south-1.compute.internal
* kube-flannel-ds-wc2pg
* kube-controller-manager-ip-172-20-59-185.ap-south-1.compute.internal
* kube-apiserver-ip-172-20-59-185.ap-south-1.compute.internal
* dns-controller-1752599831-zf0s4
* kube-scheduler-ip-172-20-59-185.ap-south-1.compute.internal
* etcd-server-ip-172-20-59-185.ap-south-1.compute.internal
* etcd-server-events-ip-172-20-59-185.ap-south-1.compute.internal
* kube2iam-kube2iam-fgcqg


 running on the master node have the same IP as the master. 


**Find External IPs of nodes **
`kubectl get nodes -o wide`