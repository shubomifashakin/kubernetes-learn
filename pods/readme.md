# Pods

A pod is the smallest deployable unit in Kubernetes. It represents a single instance of a running process in your cluster.

## Creating a Pod using kubectl run

We can easily create a pod by using the simple command below

```bash
kubectl run <pod-name> --image=<image-name> --namespace=<namespace-name>
```

If we dont specify the namespace to put the pod in, it would be created in the default namespace

```bash
kubectl run nginx --image=nginx --namespace=dev
```

This creates a pod named `nginx` in the `dev` namespace using the `nginx` image

## Creating a pod from a spec file

We can also create a pod by using a spec file. This is useful when we want to create a pod with more complex configuration.

```bash
kubectl create -f <spec-file-path>
```

## Listing pods

To list pods, you can use the following command

```bash
kubectl get pods --namespace=<namespace-name>
```

If we dont specify the namespace to list pods from, it would list pods from the default namespace

## Deleting a pod

To delete a pod, you can use the following command

```bash
kubectl delete pod <pod-name> --namespace=<namespace-name>
```

If we dont specify the namespace to delete a pod from, it would delete the pod from the default namespace

## Getting pod details

To get details about a pod, you can use the following command

```bash
kubectl get pod <pod-name> --namespace=<namespace-name> -o yaml
```

This will return the pod details in yaml format

## Getting detailed description of a pod

To get a detailed description of a pod, you can use the following command

```bash
kubectl describe pod <pod-name> --namespace=<namespace-name>
```

This will return the pod description in a more human-readable format
