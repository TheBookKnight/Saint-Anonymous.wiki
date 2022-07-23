1. Stop the current Saint Anonymous Docker container 
```
docker stop {CONTAINER ID}
```
2. Remove the Docker container
```
docker rm {CONTAINER ID}
```
3. Delete the Saint Anonymous Docker image
```
docker rmi {IMAGE ID}
```
4. Pull the latest image and run the image via container
```
docker run -d --restart on-failure {IMAGE ID}
```