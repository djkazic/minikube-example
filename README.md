Instructions:

1. First, build version 1 of the app image:

`docker build -t myapp:1 .`

2. Then, load the image into minikube:

`minikube image load myapp:1`

3. Now, deploy the application using kubectl.

`kubectl apply -f deploy.yaml`

4. Wait for the pod to be spawned:

`kubectl get pod`

5. Use kubectl to port-forward, do this in a terminal tab:

`kubectl port-forward svc/myapp 8080:8080`

6. Use curl to hit the endpoint. Afterwards, Ctrl+C the port-forward.

`curl localhost:8080`

7. Now modify app.py. Change the 1 to a 2.

8. Build a new image version:

`docker build -t myapp:2 .`

9. Load the image into minikube:

`minikube image load myapp:2`

10. Update the deployment:

`kubectl set image deployment/myapp myapp=myapp:2`

11. Wait for the pod to be replaced:

`kubectl get pod`

12. Setup the port-forward:

`kubectl port-forward svc/myapp 8080:8080`

13. Use curl to hit the endpoint.

`curl localhost:8080`