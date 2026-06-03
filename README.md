**Program 1 — Docker Commands**

```
docker --version
docker version
docker info

docker pull hello-world
docker pull ubuntu
docker pull nginx
docker images

docker run hello-world
docker run -it --name myubuntu ubuntu bash

docker ps -a
docker start myubuntu
docker exec -it myubuntu bash
docker restart myubuntu
docker inspect myubuntu
docker stop myubuntu
docker rm myubuntu

docker run -d -p 8080:80 --name mynginx nginx
docker port mynginx
docker logs mynginx
docker stop mynginx
docker rm mynginx

docker login
docker tag nginx <yourusername>/mynginx
docker push <yourusername>/mynginx
docker rmi <yourusername>/mynginx
docker pull <yourusername>/mynginx
```

---

**Program 2 — Build a Docker Image**

```
mkdir myapp
cd myapp
```

`index.html`:
```html
<h1>Hello from Docker Application</h1>
```

`Dockerfile` (no extension):
```
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

```
docker build -t myappimage .
docker images
docker run -d -p 8080:80 --name myappcontainer myappimage
docker stop myappcontainer
docker rm myappcontainer
```

---

**Program 3 — Docker Compose**

`docker-compose.yml`:
```yaml
version: '3'
services:
  web1:
    image: nginx
    ports:
      - "8081:80"
  web2:
    image: nginx
    ports:
      - "8082:80"
```

```
docker-compose up -d
docker ps
docker-compose down
```

Open `http://localhost:8081` and `http://localhost:8082` to verify.

---

**Program 4 — Setup Kubernetes + Deploy Nginx**

Enable Kubernetes: Docker Desktop → Settings → Kubernetes → Enable → Apply & Restart → wait ~5 min

```
kubectl get nodes
kubectl cluster-info
kubectl get all

kubectl create deployment nginx --image=nginx
kubectl get pods
kubectl describe deployment nginx

kubectl expose deployment nginx --type=NodePort --port=80
kubectl get services

kubectl scale deployment nginx --replicas=3
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods

kubectl delete deployment nginx
kubectl delete service nginx
```

Open `http://localhost:<NodePort>` (get port number from `kubectl get services`).

---

**Program 5 — Deploy Nginx and Access via Browser**

```
kubectl create deployment nginx-app --image=nginx
kubectl get pods

kubectl expose deployment nginx-app --type=NodePort --port=80
kubectl get services nginx-app
```

Open `http://localhost:<NodePort>` in browser.

If that doesn't work, use port-forward instead:
```
kubectl port-forward deployment/nginx-app 8080:80
```
Then open `http://localhost:8080` (keep terminal open).

```
kubectl delete deployment nginx-app
kubectl delete service nginx-app
```
