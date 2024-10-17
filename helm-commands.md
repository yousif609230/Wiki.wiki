* helm list >> to list all helm deployments in all namespaces  
* helm repo list >> list all installed repo  
* helm repo add (Name) (url) >> to download the repo  
* helm install (AnyName) (chartName) --version (VerNum)  >> to install the app with default values  
* helm install (AnyName) (chartName) --version (VerNum) --set (key=Values)  >> to install the app with custom values 
* helm install (AnyName) (chartName) --version (VerNum) --dry-run  >> to dry run the installation or the app  
* helm install (AnyName) (chartName) --version (VerNum)  >> to install the app with default values  
* helm upgrade (AnyName) (chartName) --version (VerNum)  >> to upgrade the app with new values or versions  
* helm template (AnyName) (chartName) --version (VerNum) >> to get output of all yaml files in this chart  
* helm get manifest (ReleaseName) --revision (revNumber) >> to get yaml manifest  
* helm get notes (ReleaseName) >> to get information output simmilier to what you are getting when installing the app  
* helm get values (ReleaseName) >> to get values [--set ] provided by user when installed the app  
* helm get values (ReleaseName) --revision (revNumber) >> to get values [--set ] provided by user when installed the app for specific revision  
* helm history (ReleaseName) >> to get deployments history  
* helm install (AnyName) (chartName) --version (VerNum) --wait --timeout (Seconds) >> this will not show you success install untill pods are in running status  
* helm install (AnyName) (chartName) --version (VerNum) --atomic --timeout (Seconds) >> this will not show you success install untill pods are in running status , if the pods failed it will rollback to the previos version automatecally 
* helm package (ChartName) >> to package your custom helm chart


