Postgress password:
postgresql://devops:devops@postgres:5432/devops_game
postgresql://user:password@hostname:port/db_name

docker exec -it kubebasics-worker2 crictl images

Issue:Kubernetes ImagePullBackOff occurred because it tried to pull devops-game:latest from Docker Hub (docker.io/library), where the image was unavailable or access was denied.
Fix: 
 check imagemavailble in node - docker exec -it kubebasics-worker2 crictl images
 apply set imagePullPolicy: IfNotPresent in your Deployment YAML.


docker build -t appwithdb:1.0 .

kind load docker-image appwithdb:1.0 --name day2


 postgresql://postgres:Admin1234@10.96.66.160:5432/postgres

 postgresql://{user}:{password}@{host}:5432/{db_name}


 kubectl run busybox --image=busybox:1.36 --restart=Never -it --rm -- sh


 160.66.96.10.in-addr.arpa	name = postgres-service.default.svc.cluster.local


postgres-service   default   

if you cretease aservice A in namespace B -> dns will be  A.B.svc.cluster.local
