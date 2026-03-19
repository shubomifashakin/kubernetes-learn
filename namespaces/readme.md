# Namespaces

A namespace in Kubernetes is essentially a logical grouping of resources within a cluster. It’s like a virtual partition that lets you organize and isolate workloads.
Here’s what that means in practice:

- **Grouping**: You can put related resources (pods, services, deployments, etc.) into the same namespace. For example, `frontend`, `backend`, `dev`, `prod`.
- **Isolation**: Namespaces provide a scope for names. Two pods in different namespaces can have the same name without conflict.
- **Resource management**: You can apply resource quotas, limits, and policies at the namespace level.
- **Multi-tenancy**: In shared clusters, namespaces separate different teams or projects so they don’t interfere with each other.

Think of a namespace as a **folder** inside your Kubernetes cluster. The cluster is the filesystem, and each namespace is a folder where you keep related files (resources)

In Kubernetes, every service gets a **DNS entry** inside the cluster. The fully qualified domain name (FQDN) format is:

`<service-name>.<namespace-name>.svc.cluster.local`

Here’s how it works:

- **service-name** → the name of the Service object.
- **namespace** → the namespace where that Service lives.
- **svc** → indicates it’s a Service resource.
- **cluster.local** → the default cluster domain suffix.

So if you have:

- A Service called `frontend` in the namespace `production`,
- Pods in another namespace (say `staging`) want to connect,

They’d reach it at:

`frontend.production.svc.cluster.local`

But if you have a service called `frontend` in the same namespace, you can just use the service name:

`frontend`

You can easily create a namespace by using the following command

```bash
kubectl create namespace name-you-want
```

## Changing the default namespace

By default, all resources created would be in the `default` namespace. To change the default namespace, you can use the following command:

```bash
kubectl config set-context $(kubectl config current-context) --namespace=<namespace-name>
```

## Deleting a namespace

To delete a namespace, you can use the following command

```bash
kubectl delete namespace <namespace-name>
```

If we delete a namespace, all resources in that namespace will also be deleted. So be careful when deleting a namespace
