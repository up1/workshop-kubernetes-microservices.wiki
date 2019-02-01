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

REPOSITORY                   TAG                  IMAGE ID      CREATED             SIZE
somkiat/department-service   latest               9d9f21fcf002      27 seconds ago      138MB
somkiat/company-service      latest               95c910d79483      30 seconds ago      138MB
```

### 4. Push Docker Image to Docker Hub(Registry)
```
$docker login
$docker image push somkiat/department-service:latest
$docker image push somkiat/company-service:latest
```


