# Deployment

kubectl apply -f kubernetes/

Verify:

kubectl get pods -n nexoryx-jupyterhub
kubectl get svc -n nexoryx-jupyterhub
kubectl get ingress -n nexoryx-jupyterhub
