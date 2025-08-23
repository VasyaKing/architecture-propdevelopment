kubectl run front-end-app -n dev --image=nginx:alpine --labels=role=front-end --port=80 --expose
kubectl run back-end-api-app -n dev --image=nginx:alpine --labels=role=back-end-api --port=80 --expose
kubectl run admin-front-end-app -n dev --image=nginx:alpine --labels=role=admin-front-end --port=80 --expose
kubectl run admin-back-end-api-app -n dev --image=nginx:alpine --labels=role=admin-back-end-api --port=80 --expose

kubectl apply -f non-admin-api-allow.yaml