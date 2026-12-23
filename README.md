# ITI-Project - Kubernetes manifests for the Docker voting app

Kubernetes manifests for Docker's [example-voting-app](https://github.com/dockersamples/example-voting-app):
a vote page, a result page, a worker, Redis and Postgres, running in a `vote` namespace. Written
during the ITI Cloud Architecture training (July 2025) and rebuilt afterwards so the pieces actually
connect to each other.

**Status: written and validated, not yet run on a cluster.** Every manifest here passes a schema
check and the cross-references between Services, Deployments, the volume and the Secret resolve.
What has not happened is `kubectl apply` against a live cluster, so nothing in this README claims
the app has served a vote. The "What is verified" section lists exactly what was checked and what
was not.

## How the pieces fit

```mermaid
flowchart LR
  browser["Browser"] -->|"NodePort 31000"| vote["vote-front<br/>2 replicas"]
  browser -->|"NodePort 31001"| result["result<br/>2 replicas"]
  vote -->|"redis:6379"| redis["redis<br/>1 replica"]
  worker["worker-vote<br/>1 replica"] -->|"redis:6379"| redis
  worker -->|"db:5432"| db["postgres<br/>1 replica<br/>1Gi PVC"]
  result -->|"db:5432"| db
```

The vote page writes to Redis. The worker reads each vote from Redis and writes it to Postgres. The
result page reads the totals from Postgres. Redis and Postgres are reachable only inside the
cluster; the two web front ends are exposed with NodePorts.

## What is mine and what is Docker's

The application images are Docker's published sample images: `dockersamples/examplevotingapp_vote`,
`_result` and `_worker`. I did not write that application.

What I configured is the Kubernetes side: the five Deployments with their replica counts, resource
requests and limits and health probes, the two ClusterIP Services for the backends, the two NodePort
Services for the front ends, the PersistentVolumeClaim for Postgres, the ResourceQuota and the
namespace.

## What is in this repository

| File | Object | What it defines |
|---|---|---|
| `namespace-definition.yml` | `Namespace/vote` | The namespace everything else is created in |
| `postgres-pvc.yml` | `PersistentVolumeClaim/postgres-data` | 1Gi, ReadWriteOnce, for the Postgres data directory |
| `postgresql.yml` | `Deployment/postgres` | Postgres 17, 1 replica, password from a Secret, data on the claim, `pg_isready` probes |
| `redis.yml` | `Deployment/redis` | Redis 7.4, 1 replica, `redis-cli ping` probes |
| `voting.yml` | `Deployment/vote-front` | The vote page, 2 replicas, HTTP probes on `/` |
| `result.yml` | `Deployment/result` | The result page, 2 replicas, HTTP probes on `/` |
| `worker-app.yml` | `Deployment/worker-vote` | The worker, 1 replica, process-level probes |
| `cluster-postgres.yml` | `Service/db` | ClusterIP on 5432, the name the images connect to |
| `cluster-redis.yml` | `Service/redis` | ClusterIP on 6379 |
| `nodeport-voting.yml` | `Service/vote-front-service` | NodePort 31000 to the vote page |
| `nodeport-result.yml` | `Service/result-service` | NodePort 31001 to the result page |
| `quota.yml` | `ResourceQuota/quota-vote` | Caps the `vote` namespace at 2 CPU / 2Gi of requests, 4 CPU / 4Gi of limits and 10 pods |

## How to apply it

The order matters: the Secret and the claim have to exist before the pods that use them.

```bash
kubectl apply -f namespace-definition.yml

# The database password. It has to be the value the app images expect; see below.
kubectl create secret generic postgres-secret -n vote \
  --from-literal=POSTGRES_PASSWORD=postgres

kubectl apply -f postgres-pvc.yml
kubectl apply -f postgresql.yml -f redis.yml
kubectl apply -f cluster-postgres.yml -f cluster-redis.yml
kubectl apply -f voting.yml -f result.yml -f worker-app.yml
kubectl apply -f nodeport-voting.yml -f nodeport-result.yml
kubectl apply -f quota.yml

kubectl get all,pvc,quota -n vote
```

Then open `http://<node-ip>:31000` for the vote page and `http://<node-ip>:31001` for the results.

The claim uses the cluster's default StorageClass. On a cluster with no default StorageClass the
claim stays `Pending` and Postgres never starts; in that case set `storageClassName` in
`postgres-pvc.yml` to a class that exists.

### On a local cluster with kind

A three-node cluster is not needed for this stack; one node is enough to see the
pieces connect. These are the commands, in the order that works:

```bash
kind create cluster --name vote-lab
kubectl config use-context kind-vote-lab
```

Then the apply steps above, in the same order, from this directory. Wait for the
Deployments to become available instead of watching `kubectl get pods` by hand:

```bash
kubectl wait --for=condition=available --timeout=300s -n vote deployment --all
kubectl get pods,svc,pvc,quota -n vote
```

kind does not publish node ports to your machine unless the cluster was created
with `extraPortMappings`, so the NodePort Services are reachable inside the
cluster but not at `http://localhost:31000`. Reach the pages with a port-forward
instead:

```bash
kubectl -n vote port-forward svc/vote-front-service 8080:80 &
kubectl -n vote port-forward svc/result-service 8081:80 &
# http://localhost:8080 for the vote page, http://localhost:8081 for the results
```

Cast a vote on 8080, then reload 8081: the count comes back through the worker
and Postgres, which is the whole path in one action.

When you are done:

```bash
kind delete cluster --name vote-lab
```

Two things to know before you start. The three sample images are pinned by
digest, so check that the digest resolves for your machine's architecture with
`docker manifest inspect <image>@<digest>` if you are on arm64; the digests in
these manifests were resolved on amd64. And on a cluster with no default
StorageClass the Postgres claim stays `Pending`, as the note above says.

## The database password, and why it is `postgres`

The published sample images do not read the database connection from the environment. They contain
it:

- the result page connects to `postgres://postgres:postgres@db/postgres`,
- the worker connects to `Server=db;Username=postgres;Password=postgres;`,
- the vote page and the worker reach Redis at the hostname `redis`.

So three things are fixed by the images and cannot be changed from a manifest: the database Service
has to be named `db`, the user has to be `postgres`, and the password has to be `postgres`. That is
why the command above passes `postgres`, and why the Service is called `db` rather than something
more descriptive.

The password still lives in a Secret rather than in the manifest, so no credential is committed
here, and the Postgres Deployment reads it with `secretKeyRef`. It is worth being clear about what
that buys: it keeps the value out of the repository and out of `kubectl apply` output. It does not
make this a strong password. Making the password configurable means building images from the app
source with the connection string read from the environment.

The old version of this repository had the password written into `postgresql.yml` in plain text.
That value is still in the git history; it was a throwaway for a local lab, but if it was ever
reused anywhere real, change it there.

## What is verified, and how

Done without a cluster:

- **Schema:** `kubeconform -strict -kubernetes-version 1.31.0` against all 12 manifests: 12 valid, 0
  invalid, 0 errors. Strict mode rejects fields the API server would ignore.
- **No duplicate keys:** every file was parsed with a loader that fails on a repeated key, which is
  the first thing a Kubernetes client rejects a YAML file for. The duplicates in the four original
  Service files are gone.
- **Cross-references:** a script checks that each Service selector matches exactly one Deployment,
  that every named `targetPort` exists as a named `containerPort` on that Deployment, that the
  volume references an existing PersistentVolumeClaim, that the `secretKeyRef` name and key match
  what the apply steps create, that no password appears as a literal, that both NodePorts are unique
  and in range, and that the seven pods' requests and limits fit under the ResourceQuota
  (1.3 CPU and 768Mi requested, 3.2 CPU and 1.5Gi limited, against a 2 / 2Gi and 4 / 4Gi cap).
- **Probe commands exist in the images:** `pg_isready` and `redis-cli` were found in the published
  layers of `postgres:17-alpine` and `redis:7.4-alpine`, and `/bin/sh` and `/bin/grep` in the base
  layer of the worker image. A probe that calls a binary the image does not have would fail forever.
- **Images resolve:** `postgres:17-alpine` and `redis:7.4-alpine` both exist on Docker Hub, and the
  three sample images are pinned by digest.

Not verified:

- **Nothing has been applied to a cluster.** No pod has started, no vote has been cast, no page has
  been served. The first `kubectl apply` is still the real test.
- **Probe behaviour under a kubelet** is untested. The commands are correct and the binaries exist,
  but the timings (`initialDelaySeconds`, thresholds) have not been tuned against a real start-up.
- **The worker probe is weak by nature.** The worker serves no port and its image ships no health
  tool, so its probe only checks that PID 1 is a live process. It catches a crashed or wedged
  container; it does not tell you whether the worker is keeping up with votes.

## When the first apply goes wrong

The five things that actually stop this stack on a fresh cluster, and what each
one means. None of them is a bug in the manifests; they are the assumptions the
manifests make, made visible.

| What you see | What it means | What to do |
| --- | --- | --- |
| The postgres pod stays `Pending` with `pod has unbound immediate PersistentVolumeClaims` | the cluster has no default StorageClass, so the 1Gi claim is never bound | set `storageClassName` in `postgres-pvc.yml` to a class that exists, or install a provisioner |
| The postgres pod is in `CreateContainerConfigError` | the `postgres-secret` Secret does not exist yet, and the pod reads `POSTGRES_PASSWORD` from it | run the `kubectl create secret` step before the Deployments, in the order above |
| `Error from server (Forbidden): exceeded quota: quota-vote, requested: pods=1` | the namespace is at its 10-pod cap, usually because pods from an earlier apply are still there | `kubectl get pods -n vote` and delete what is left over |
| A pod is refused for CPU or memory | the quota allows 2 CPU and 2Gi of requests; the seven pods in this repository request 1.3 CPU and 768Mi, so a second copy of the stack or a scaled-up Deployment crosses the line | scale back down, or raise `requests` in `quota.yml` and re-apply it |
| `ImagePullBackOff` on the vote, result or worker pods | the node cannot pull the digest: a registry rate limit, or an arm64 node and an amd64-only digest | `docker manifest inspect` the image, and run the cluster on amd64 if the digest is amd64-only |
| The result page shows no votes after voting | the worker has not written yet, or it cannot reach `db` | `kubectl logs -n vote deploy/worker-vote`, then check that the Service is still named `db` |
| The vote page does not load at `http://<node-ip>:31000` on kind | kind does not forward node ports without `extraPortMappings` at cluster creation | use the port-forward commands above |

## Known limitations

- Postgres is a single replica with a ReadWriteOnce claim and `strategy: Recreate`, so a restart
  means a short outage. It is not highly available, by design for a lab.
- No Ingress: the two front ends are exposed with NodePorts, which is fine on a local cluster and
  not how you would expose them in production.
- The containers run as the images' default users. No `securityContext`, no read-only root
  filesystem, and no NetworkPolicy restricting which pods may reach the database.
- No HorizontalPodAutoscaler and no PodDisruptionBudget.
- The sample images are Docker's 2024 builds. They are pinned so they will not drift, but they are
  not maintained by me.

## What I would do next

1. Apply it to a real cluster (kind or a small managed one) and record the output: pods running, a
   vote cast, the result page updating, and a pod deleted and recreated with its data still there.
2. Add an Ingress in front of the two NodePort Services.
3. Add a `securityContext` (non-root, read-only root, no privilege escalation) once I have checked
   each image still starts with it.
4. Add NetworkPolicies so only the worker and the result page can reach Postgres.
5. Tune the probes against the real start-up times measured in step 1.

## License

MIT, see [LICENSE](LICENSE).
