## Workshop on PWD (Play with Docker)

### 1. Clone from github
```
$git clone https://github.com/up1/workshop-kubernetes-microservices.git
```

### 2. Build project with Apache Maven (Docker)
```
$cd workshop-kubernetes-microservices
$docker run --rm -v $(pwd):/src -w /src maven:3.6.0-jdk-8-alpine mvn clean package
```

### 3. Create Docker Image with Docker Compose
```
$docker-compose build
$docker image ls
```


