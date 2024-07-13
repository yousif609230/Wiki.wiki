## minikube
* minikube start >> to start the cluster  
* minikube stop >> to stop the cluster  
* minikube status >> to see the status of the cluster  
* minikube service list OR minikube service (serviceName) >> when you create service like loadbalancer it will shows you here the url to the service  

## kubectl  
* get namespace >> to check namespaces  
* get pods >> to see the pods  
* get deploy >> to check deployments  
* get nodes >> to check all workers and controller on the cluster  
* exec <<PodName>> -c [<ContainerName>] >> to open the container and execute command within it  
* api-resources >> shows all the api resources you can use like pod , deploy , cronjob ...  

## Node Managment
* kubectl drain <NodeName> >> to remove the node from the cluster
* kubectl drain <NodeName> --ignore-daemonsets >> to remove the node from the cluster with ignore if any daemonset is apply
* kubectl uncordon <NodeName>  >> to revert the node back to the cluster
