## se crea 
kubectl apply -f k8s\manifests\00-namespace.yml
kubectl apply -f k8s\manifests\01-secreto-mongodb.yml
kubectl apply -f k8s\manifests\02-mongodb-persistente.yml
kubectl apply -f k8s\manifests\03-productor.yml
kubectl apply -f k8s\manifests\04-cliente-web.yml

## logs del productor
kubectl logs -n monitoreo deploy/productor-sensor -f

## Para ver en la web
minikube service -n monitoreo servicio-cliente-web --url

## Prueba de resiliencia:
kubectl delete pod -n monitoreo -l app=mongodb
kubectl get pods -n monitoreo -w

## el PVC Bound:
kubectl get pvc -n monitoreo

## para verifica el estado
kubectl get pods -n monitoreo
kubectl get pvc -n monitoreo
kubectl get svc -n monitoreo