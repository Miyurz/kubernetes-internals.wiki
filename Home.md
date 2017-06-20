**Find kubernetes pods in system namespace, kube-system and sort them by pod IP**
`kubectl get po -n kube-system -o wide --sort-by={status.podIP}`

