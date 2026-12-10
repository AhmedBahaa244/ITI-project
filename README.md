# ITI-Project - Kubernetes manifests for the Docker voting app

A follow-along exercise from the ITI Cloud Architecture training (July 2025): the Kubernetes
manifests for Docker's own [example-voting-app](https://github.com/docker/example-voting-app),
written by hand and applied to a local cluster.

**Status: a learning exercise, not a working deployment.** The application images are Docker's, not
mine. What is mine is the Kubernetes configuration below. The manifests describe the topology, but
they are not wired end to end (see [Known gaps](#known-gaps)), and nothing here is running.

## What is in this repository

| File | Object | What it defines |
|---|---|---|
| `namespace-definition.yml` | `Namespace/vote` | The namespace everything else is created in |
| `postgresql.yml` | `Deployment/postgres` | Postgres, 1 replica, CPU and memory requests and limits, password read from the `postgres-secret` Secret |
| `redis.yml` | `Deployment/redis` | Redis, 1 replica, CPU and memory requests and limits |
| `voting.yml` | `Deployment/vot-front` | Vote front end, 2 replicas |
| `result.yml` | `Deployment/result` | Result front end, 2 replicas |
| `worker-app.yml` | `Deployment/worker-vote` | Worker, 1 replica |
| `cluster-postgres.yml` | `Service/db-service` | ClusterIP on port 5432 |
| `cluster-redis.yml` | `Service/redis-service` | ClusterIP on port 6379 |
| `nodeport-voting.yml` | `Service/vot-front-service` | NodePort 31000 for the vote page |
| `nodeport-result.yml` | `Service/result-service` | NodePort 31001 for the result page |
| `quota.yml` | `ResourceQuota/quota-vote` | Caps 2 CPU and 2Gi of requests, 4 CPU and 4Gi of limits, 15 pods |

What I configured myself is the Kubernetes side: the five Deployments with their replica counts and
resource requests and limits, the two ClusterIP Services for the backends, the two NodePort Services
for the web front ends, the namespace and the ResourceQuota. The application images
(`docker/example-voting-app-vote`, `-result`, `-worker`, plus `postgres` and `redis`) are Docker's
sample images, and I did not write that application.

## How to apply it

```bash
kubectl apply -f namespace-definition.yml

# create the database password as a Secret; do not commit a password to the repository
kubectl create secret generic postgres-secret -n vote \
  --from-literal=POSTGRES_PASSWORD='choose-a-password'

kubectl apply -f postgresql.yml -f redis.yml -f voting.yml -f result.yml -f worker-app.yml
kubectl apply -f cluster-postgres.yml -f cluster-redis.yml \
              -f nodeport-voting.yml -f nodeport-result.yml
kubectl apply -f quota.yml

kubectl get all -n vote
```

The two web front ends are exposed as NodePorts: the vote page on `http://<node-ip>:31000` and the
result page on `http://<node-ip>:31001`.

## The database password

`postgresql.yml` used to set `POSTGRES_PASSWORD` to a literal value inside the manifest, in a public
repository. It now reads the value from a Secret called `postgres-secret` in the `vote` namespace,
created with the command above. No password is committed in this repository.

Removing it from the file does not undo the exposure: the old value is still in this repository's
git history. It was a throwaway value for a local lab, but if it was ever reused anywhere that
matters, treat it as exposed and change it there.

## Known gaps

- **The application is not wired to this database.** The vote, worker and result containers get no
  database connection settings, and the Postgres Service is named `db-service`. Docker's sample
  images expect a host called `db` and the `postgres` superuser, so as committed the front ends and
  the worker will not reach this database. Making them work means adding the connection environment
  variables and matching the credentials on both sides.
- **Postgres has no persistent volume.** It runs as a Deployment with no PVC, so its data is lost
  whenever the pod is recreated.
- **No probes.** None of the five Deployments has a readiness or liveness probe.
- **The ResourceQuota has no namespace**, so it is created in `default` and does not limit the
  `vote` namespace at all.
- **Images are unpinned.** No image carries a version tag, so every pull takes `latest`.
- **No Ingress.** The two web front ends are exposed with NodePorts rather than through an Ingress.
- **Each Service file sets `type:` twice**, once near the top of `spec` and once at the bottom. It
  should be one line, and a parser that rejects duplicate keys stops on these files.
- **The name `vot-front` is missing an "e"** in the Deployment, the Service and their selectors. It
  is consistent, so it works, but it is a typo in three places.

## What I would do next

1. Make it actually run end to end: add the database connection environment variables to the vote,
   worker and result Deployments, match them to the Postgres Service and credentials, then check
   that a vote cast appears on the result page.
2. Move Postgres to a StatefulSet with a PersistentVolumeClaim.
3. Add readiness and liveness probes to the five Deployments.
4. Set the namespace on the ResourceQuota and confirm with `kubectl describe quota -n vote`.
5. Pin the image tags, remove the duplicate `type:` keys and fix the `vot-front` typo.
6. Put an Ingress in front of the two front ends instead of two NodePorts.
