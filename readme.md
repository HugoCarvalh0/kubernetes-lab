# Kubernetes com Kind -- Laboratório Prático

## Visão Geral

Este guia te acompanha passo a passo para criar um cluster Kubernetes
usando Kind, fazer deploy de uma aplicação Node.js, expor via Service e
acessar utilizando `kubectl port-forward`.

------------------------------------------------------------------------

## 🧪 1. Criando o Cluster Kubernetes com Kind

### Instalar Docker (se necessário)

``` bash
sudo apt install docker.io -y
```

### Instalar Kind

``` bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64   && chmod +x ./kind   && sudo mv ./kind /usr/local/bin/
```

### Criar o cluster

``` bash
kind create cluster --name devops-cluster
```

------------------------------------------------------------------------

## 🧪 2. Criar a Aplicação Node.js

### Criar a pasta do projeto

``` bash
mkdir app && cd app
```

### server.js

``` js
const http = require("http");

const server = http.createServer((req, res) => {
  res.end("Olá do Kubernetes! 🚀");
});

server.listen(3000, () => console.log("Servidor rodando na porta 3000"));
```

### package.json

``` json
{
  "name": "k8s-app",
  "version": "1.0.0",
  "main": "server.js"
}
```

### Dockerfile

``` dockerfile
FROM node:18-alpine

WORKDIR /app
COPY . .
CMD ["node", "server.js"]
```

### Build da imagem

``` bash
docker build -t k8s-app:v1 .
kind load docker-image k8s-app:v1 --name devops-cluster
```

------------------------------------------------------------------------

## 🧪 3. Criar os Manifests Kubernetes

Criar a pasta:

``` bash
mkdir k8s && cd k8s
```

### deployment.yaml

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: k8s-app-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: k8s-app
  template:
    metadata:
      labels:
        app: k8s-app
    spec:
      containers:
        - name: k8s-app
          image: k8s-app:v1
          ports:
            - containerPort: 3000
```

### service.yaml

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: k8s-app-service
spec:
  type: NodePort
  selector:
    app: k8s-app
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30080
```

Aplicar os arquivos:

``` bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

------------------------------------------------------------------------

## 🧪 4. Acessando a Aplicação (Método Garantido)

Como o Kind não expõe portas NodePort automaticamente sem configuração
extra, usamos o método mais simples:

### Usar kubectl port-forward

``` bash
kubectl port-forward service/k8s-app-service 3000:3000
```

Acessar no navegador:

    http://localhost:3000

------------------------------------------------------------------------

## 🧪 5. Atualizar a Aplicação (Opcional)

``` bash
docker build -t k8s-app:v2 .
kind load docker-image k8s-app:v2 --name devops-cluster
kubectl set image deployment/k8s-app-deployment k8s-app=k8s-app:v2
```

------------------------------------------------------------------------

## 🧪 6. Escalar a Aplicação (Opcional)

``` bash
kubectl scale deployment k8s-app-deployment --replicas=5
```

------------------------------------------------------------------------

## 🎉 Resultado Final

Ao final deste laboratório você terá: - Um cluster Kubernetes criado com
Kind\
- Uma aplicação Node.js rodando em múltiplos Pods\
- Um Service expondo a aplicação\
- Acesso garantido usando port-forward

Esse é o fluxo fundamental utilizado em ambientes reais de DevOps.
