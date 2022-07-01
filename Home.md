# Welcome to the K8S wiki!

## What is Kubernetes?
Kubernetes is a portable, extensible, open-source platform for managing containerized workloads and services, that facilitates both declarative configuration and automation. It has a large, rapidly growing ecosystem. Kubernetes services, support, and tools are widely available.

## Why you need Kubernetes and what it can do
Containers are a good way to bundle and run your applications. 
In a production environment, you need to manage the containers that run the applications and ensure that there is no downtime. 

For example, if a container goes down, another container needs to start. Wouldn't it be easier if this behaviour was handled by a system?

* Kubernetes provides you with a framework to run distributed systems resiliently. 
* It takes care of scaling and failover for your application, provides deployment patterns, and more. For example, Kubernetes can easily manage a canary deployment for your system.

## Kubernetes provides you with:
### Self-healing
  Kubernetes restarts containers that fail, replaces containers, kills containers that don't respond to your user-defined health check, and doesn't advertise them to clients until they are ready to serve.

### Secret and configuration management
 Kubernetes lets you store and manage sensitive information, such as passwords, OAuth tokens, and SSH keys. You can deploy and update secrets and application configuration without rebuilding your container images, and without exposing secrets in your stack configuration.

### Service discovery  & load balancing Kubernetes
   can expose a container using the DNS name or using their own IP address.If traffic to a container is high, Kubernetes is able to load balance and distribute the network traffic so that the deployment is stable.

### Storage orchestration
  Kubernetes allows you to automatically mount a storage system of your choice, such as local storages, public cloud providers, and more.

### Automated rollouts and rollbacks
  You can describe the desired state for your deployed containers using Kubernetes, and it can change the actual state to the desired state at a controlled rate. For example, you can automate Kubernetes to create new containers for your deployment, remove existing containers and adopt all their resources to the new container.

### Automatic bin packing

You provide Kubernetes with a cluster of nodes that it can use to run containerized tasks. You tell Kubernetes how much CPU and memory (RAM) each container needs. Kubernetes can fit containers onto your nodes to make the best use of your resources.
.

## Kubernetes:
* Does not provide nor mandate a configuration language/system (for example, Jsonnet). It provides a declarative API that may be targeted by arbitrary forms of declarative specifications.
* Does not provide nor adopt any comprehensive machine configuration, maintenance, management, or self-healing systems.
* Does not limit the types of applications supported. Kubernetes aims to support an extremely diverse variety of workloads, including stateless, stateful, and data-processing workloads. If an application can run in a container, it should run great on Kubernetes.
* Does not deploy source code and does not build your application. Continuous Integration, Delivery, and Deployment (CI/CD) workflows are determined by organization cultures and preferences as well as technical requirements.
* Does not provide application-level services, such as middleware (for example, message buses), data-processing frameworks (for example, Spark), databases (for example, MySQL), caches, nor cluster storage systems (for example, Ceph) as built-in services. Such components can run on Kubernetes, and/or can be accessed by applications running on Kubernetes through portable mechanisms, such as the Open Service Broker.
* Does not dictate logging, monitoring, or alerting solutions. It provides some integrations as proof of concept, and mechanisms to collect and export metrics.
* Additionally, Kubernetes is not a mere orchestration system. In fact, it eliminates the need for orchestration. The technical definition of orchestration is execution of a defined workflow: first do A, then B, then C. In contrast, Kubernetes comprises a set of independent, composable control processes that continuously drive the current state towards the provided desired state. It shouldn't matter how you get from A to C. Centralized control is also not required. This results in a system that is easier to use and more powerful, robust, resilient, and extensible

## What Kubernetes is not
Kubernetes is not a traditional, all-inclusive PaaS (Platform as a Service) system. Since Kubernetes operates at the container level rather than at the hardware level, it provides some generally applicable features common to PaaS offerings, such as deployment, scaling, load balancing, and lets users integrate their logging, monitoring, and alerting solutions. However, Kubernetes is not monolithic, and these default solutions are optional and pluggable.
Kubernetes provides the building blocks for building developer platforms, but preserves user choice and flexibility where it is important

# Kubernetes architecture
![image](https://user-images.githubusercontent.com/106849943/172411266-8aa0a655-a644-47e0-b2f6-62ac9a0c6593.png)

## Need to know to get started 

### Kubectl: CLI tool for Kubernetes
   
![image](https://user-images.githubusercontent.com/106849943/176878308-07eef114-82f7-48f1-b591-b882d924d26f.png)

### Master Node:
* The main machine that controls the nodes Main entrypoint for all administrative tasks.
* It handles the orchestration of the worker nodes
   
![image](https://user-images.githubusercontent.com/106849943/176878418-5c728bea-d2e5-4001-a8d4-efebd880ae85.png)

### Worker Node:
* It is a worker machine in Kubernetes (used to be known as minion)
* This machine performs the requested tasks. Each Node is controlled by the Master Node
* Runs containers inside pods
* This is where the Docker engine runs and takes care of downloading images and starting containers
  
![image](https://user-images.githubusercontent.com/106849943/176878702-14769b23-d6ce-4b2b-b5ce-7dd3f7aa35fb.png)


### Kubelet:

* Primary node agent
* Ensures that containers are running and healthy
   
![image](https://user-images.githubusercontent.com/106849943/176878976-7ba0d5bf-e4b9-4734-9d6b-158ae0c73de9.png)

Kubernetes does not schedule containers directly, but Pods which describes how to run one or multiple containers simultaneously.

### Kubernetes Pod:
* A Pod can host multiple containers and storage volumes
* Pods are instances of Deployments (see Deployment)
* One Deployment can have multiple pods
* With Horizontal Pod Autoscaling, Pods of a Deployment can be automatically started and halted based on CPU usage
* Containers within the same pod have access to shared volumes
* Each Pod has its unique IP Address within the cluster
* Pods are up and running until someone (or a controller) destroys them
* Any data saved inside the Pod will disappear without a persistent storage

  
![image](https://user-images.githubusercontent.com/106849943/176879432-e4903a86-85f2-4da0-8be4-69b874967b2a.png)

### Deployment:
* A deployment is a blueprint for the Pods to be create (see Pod)
* Handles update of its respective Pods.
* A deployment will create a Pod by it’s spec from the template.
* Their target is to keep the Pods running and update them (with rolling-update) in a more controlled way.
* Pod(s) resource usage can be specified in the deployment.
* Deployment can scale up replicas of Pods.
  
![image](https://user-images.githubusercontent.com/106849943/176879566-8cce8335-7a32-4388-986a-7974c039bc1f.png)


![image](https://user-images.githubusercontent.com/106849943/176879624-94ae42f5-4089-4f34-80df-d7a3b0cfbcbf.png)


### Secret:
* A Secret is an object, where we can store sensitive informations like usernames and passwords.
* In the secret files, values are base64 encoded.
* To use a secret, we need to refer to the secret in our Pod.
* Or we can put it inside a volume and mount that to the container.

### Service:
* A service is responsible for making our Pods discoverable inside the network or exposing them to the internet
* A Service identifies Pods by its LabelSelector

There are 3 types of services:

ClusterIP:
* The deployment is only visible inside the cluster
* The deployment gets an internal ClusterIP assigned to it
* Traffic is load balanced between the Pods of the deployment

Node Port:
* The deployment is visible inside the cluster
* The deployment is bound to a port of the Master Node
* Each Node will proxy that port to your Service
* The service is available at http(s)://<Public IP of the Cluster>:<NodePort>/
* Traffic is load balanced between the Pods of the deployment

Load Balancer:
* The deployment gets a Public IP address assigned
* The service is available at http(s)://<Public IP of the Cluster>:<80||443>/
* Traffic is load balanced between the Pods of the deployment
