My first yaml files for Kubernetes will install nginx pods and service.

https://www.youtube.com/watch?v=qmDzcu5uY1I

The first file is de the deployment file named: **nginx-deployment.yml**

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: nginx-deployment
      labels:
        app: nginx
    spec:
     replicas: 2
      selector:
       matchLabels:
          app: nginx
      template:
        metadata:
          labels:
            app: nginx
        spec:
          containers:
          - name: nginx
            image: nginx:1.16
            ports:
            - containerPort: 8080

The second file is the service file called: **nginx-service.yml**

    apiVersion: v1
    kind: Service
    metadata:
      name: nginx-service
    spec:
      selector:
        app: nginx
      ports:
        - protocol: TCP
          port: 80
          targetPort: 8080

Both are created on the server where kubectl can be run. I did it on my Kubernetes master node (pi-master).


To deploy the yml files we use this commands:

`kubectl apply -f nginx-deployment.yml`

and 

`kubectl apply -f nginx-service.yml`


Now to check if pods and service are created we use:

`kubectl get pods`

and

`kubectl get service`









To remove the pods and the service we created we use:

`kubectl remove -f nginx-deployment.yml`

and

`kubectl remove -f nginx-service.yml`

again with this command we see the status of both pods and services:

`kubectl get pods`

and

`kubectl get service`



