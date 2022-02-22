# Spring Docker
<small>Projeto base como criar imagem docker de uma aplicação Spring Boot</small>

## Gerar a primeira image docker

1. Primeiro tem gerar a buid da imagem
```shell
.\mvnw clean package
```
Testar o jar
```shell
java -jar .\target\springdocker-0.0.1-SNAPSHOT.jar 
```

2. Criar arquivo `sbbaseapi.dockerfile`
```dockerfile
FROM openjdk:11
WORKDIR /app
COPY ./target/*.jar ./application.jar
EXPOSE 8080

ENTRYPOINT java -jar application.jar
```

3. Build
```shell
docker build -f sbbaseapi.dockerfile -t jnsousa/sbbase:1.0.0 .
```
Verificar se image foi criada
```shell
docker images
REPOSITORY                   TAG         IMAGE ID       CREATED         SIZE
jnsousa/sbbase               1.0.0       674c66a772b9   4 hours ago     684MB
```

4. Agora pode criar containers com essa imagem
```shell
docker run --name sbbbaseapi1 -p 8081:8080 jnsousa/sbbase:1.0.0
```
Criar outro container
```shell
docker run --name sbbbaseapi2 -p 8082:8080 jnsousa/sbbase:1.0.0
```
Listar os containes
```shell
docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED              STATUS          PORTS                    NAMES
da6ae2c54e25   jnsousa/sbbase:1.0.0   "/bin/sh -c 'java -j…"   57 seconds ago       Up 59 seconds   0.0.0.0:8082->8080/tcp   sbbbaseapi1
7f2fb65be58a   jnsousa/sbbase:1.0.0   "/bin/sh -c 'java -j…"   About a minute ago   Up 2 minutes    0.0.0.0:8081->8080/tcp   sbbbaseapi2 
```

## Gerar images docker com estágios
<small>Processo de geração de imagem em estagio não será necessário executar o comando `.\mvnw clean package`.</small>

1. Crie o arquivo `.dockerignore`
```docker
.idea
.gitignore
Help.md
README.md
mvnw*
```

2. Criar ou atualizar o arquivo `Dockerfile`
```dockerfile
FROM maven:3.8.4-jdk-11 as build
WORKDIR /build
COPY . .
RUN mvn clean package -DskipTests

FROM openjdk:11
WORKDIR /app
COPY --from=build ./build/target/*.jar ./application.jar
EXPOSE 8080

ENTRYPOINT java -jar application.jar
```

3. Build
```shell
docker build -f sbbaseapi.dockerfile -t jnsousa/sbbaseapi:1.0.0 .
```

Verificar se criou a imagem
```shell
docker images
REPOSITORY                   TAG         IMAGE ID       CREATED              SIZE
jnsousa/sbbaseapi            1.0.0       eded6e2ecd59   About a minute ago   703MB
```

4. Agora pode criar containers com essa imagem
```shell
docker run --name sdodoker -p 8081:8080 jnsousa/sbbaseapi:1.0.0
```
Criar outro container
```shell
docker run --name sbbaseapi -p 8080:8080 -e DB_HOST=http://192.168.15.142 jnsousa/sbbaseapi:1.0.0
```
DB_HOST=http://192.168.15.142 ==> É IP maquina host


# Enviar imagem para Dockerhub

```shell
docker login
Authenticating with existing credentials...
Login Succeeded
```
# Enviar imagem
```shell
docker push jnsousa/sbbbaseapi:1.0.0
```

# Criar imagem Banco Dados

## Banco de Dados
```
docker build -f pgsbbaseapi.dockerfile -t jnsousa/pgsbbaseapi:1.0.0 .
```

## Criar container banco de dados
```
docker run --name "pgsbbaseapi" -p 5432:5432 -d jnsousa/pgsbbaseapi:1.0.0
```

#$ Docker Compose

```dockerfile
version: "3.8"

services:
  pgbaseapi:
    build:
      dockerfile: ./docker/pgsbbaseapi.dockerfile
      context: .
    image: jnsousa/pgsbbaseapi:1.0.0
    container_name: pgsbbaseapi
    ports:
      - "5432"
    networks:
      - sbbase
    volumes:
      - pgdata:/var/lib/postgresql/data
  api:
    build:
      dockerfile: ./docker/sbbaseapi.dockerfile
      context: .
    image: jnsousa/sbbaseapi:1.0.0
    container_name: sbbaseapi
    environment:
      DB_HOST: pgbaseapi
    ports:
      - "8080:8080"
    networks:
      - sbbase
    depends_on:
      - pgbaseapi

networks:
  sbbase:
    driver: bridge

volumes:
  pgdata:

```

## Build docker compose

```shell
docker compose build
```

## Executar o docker compose
```shell
docker compose up
```