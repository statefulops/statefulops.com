---
title: "Moving to PostgreSQL 19 with the Percona PostgreSQL Operator"
date: "2026-12-10T08:45:00+00:00"
tags: ['PostgreSQL']
categories: ['PostgreSQL']
authors:
  - neil_armitage
---

This really follows on from the [Getting started with PostgreSQL]({{< relref "/blog/pg-getting-started" >}}) post and expands on that to try out PostgreSQL 19.

## What's new in PostgreSQL 19

PostgreSQL 19 was released in November 2026. A few of the changes that stand out for anyone running it in production:

- **Online table rebuilds:** the new `REPACK` command, with a concurrent mode, replaces `VACUUM FULL` and `CLUSTER`. It avoids the long exclusive lock, but it still needs the disk, I/O and WAL to rewrite the table.
- **Planner control:** the `pg_plan_advice` and `pg_stash_advice` extensions let you steer the planner's choices without changing application code.
- **Autovacuum:** indexes can now be vacuumed in parallel, and a new scoring system decides which tables get vacuumed first.
- **Replication:** sequence values are now replicated, and the new `WAIT` command lets a session on a standby pause until a given WAL position has been replayed, which makes read-your-writes consistency possible on replicas.
- **For developers:** `INSERT ... ON CONFLICT DO SELECT` handles "get or create" in one statement, and window functions now support `IGNORE NULLS`.
- **Defaults:** LZ4 is now the default TOAST compression.

The full list is in the [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html).

The scripts used below can be found on [GitHub](https://github.com/statefulops/postgres-scripts/tree/main) in the `Percona-Operator-3.1.1` directory:

```shell
git clone https://github.com/statefulops/postgres-scripts.git
```

## Deploy a base cluster with an object store

The first step is to deploy a multi-node kind cluster with a way of simulating an S3-compatible object store (in this example using [RustFS](https://rustfs.com/)). Using something like RustFS ensures we are avoiding any cloud costs when testing backups and restores.

The quick and dangerous way is to run a script from GitHub:

```shell
curl -fsSL https://raw.githubusercontent.com/statefulops/kind-scripts/main/s3-with-ssl/create-cluster.sh | bash -s -- v1.37.0 percona-pg
```

The safer way is to download the script, check it's not doing anything harmful and then execute it yourself:

```shell
curl -fsSL https://raw.githubusercontent.com/statefulops/kind-scripts/main/s3-with-ssl/create-cluster.sh -o create-cluster.sh

less create-cluster.sh

chmod +x create-cluster.sh

./create-cluster.sh v1.37.0 percona-pg
```

This will deploy a control-plane node and 3 workers with zone labels, and a container running RustFS, using Kubernetes 1.37. I tend to always use zone labels even locally as it simulates multiple zone deployments.

```shell
kubectl get nodes -L topology.kubernetes.io/zone
```

```text
NAME                       STATUS   ROLES           AGE     VERSION   ZONE
percona-pg-control-plane   Ready    control-plane   3m39s   v1.37.0
percona-pg-worker          Ready    <none>          3m25s   v1.37.0   AZ-A
percona-pg-worker2         Ready    <none>          3m25s   v1.37.0   AZ-B
percona-pg-worker3         Ready    <none>          3m25s   v1.37.0   AZ-C
```

```shell
kubectl get po -n rustfs
```

```text
NAME                      READY   STATUS    RESTARTS   AGE
rustfs-574c7b89d7-5dl4d   1/1     Running   0          4m1s
```


## Install the Percona PostgreSQL Operator 3.1.1

Add the Percona Helm repo:

```shell
helm repo add percona https://percona.github.io/percona-helm-charts/
helm repo update
```

Install the operator and switch to its namespace:

```shell
kubectl create namespace pg-operator
helm install ps-operator percona/pg-operator --namespace pg-operator --version=3.1.1
```

```text
NAME: ps-operator
LAST DEPLOYED: Mon Oct 12 12:48:30 2026
NAMESPACE: pg-operator
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
1. Percona Operator for PostgreSQL is deployed.
  See if the operator Pod is running:

    kubectl get pods -l app.kubernetes.io/name=pg-operator --namespace pg-operator

  Check the operator logs if the Pod is not starting:

    export POD=$(kubectl get pods -l app.kubernetes.io/name=pg-operator --namespace pg-operator --output name)
    kubectl logs $POD --namespace=pg-operator

2. Deploy the database cluster from pg-db chart:

    helm install my-db percona/pg-db --namespace=pg-operator

Read more in our documentation: https://docs.percona.com/percona-operator-for-postgresql/2.0/
```

```shell
kubectl config set-context --current --namespace=pg-operator
```

## Create a Cluster and Connect to it

The sample deployment which comes with the operator repo is, in my view, too complex to start with so I've created some simple ones.

Review `cr-simple.yaml` and check what it's going to do, then apply it to the kind cluster. It will deploy 3 PostgreSQL pods and 3 PgBouncer pods.

```shell
cd postgres-scripts/Percona-Operator-3.1.1
kubectl apply -f cr-simple.yaml
```

Check the status and wait for it to become ready:

```shell
kubectl get perconapgcluster
```

```text
NAME       ENDPOINT                             STATUS   POSTGRES   PGBOUNCER   AGE
cluster1   cluster1-pgbouncer.pg-operator.svc   ready    3          3           2m13s
```

Once it is ready, check the pods are running OK; you should have something similar to this:

```shell
kubectl get po -o wide
```

```text
NAME                                      READY   STATUS      RESTARTS   AGE
cluster1-backup-47h4-j9d7v                0/1     Completed   0          3m14s
cluster1-instance1-62rr-0                 6/6     Running     0          4m47s
cluster1-instance1-kvrw-0                 6/6     Running     0          4m46s
cluster1-instance1-svp4-0                 6/6     Running     0          4m47s
cluster1-pgbouncer-65fb4d645c-5xlpd       2/2     Running     0          4m46s
cluster1-pgbouncer-65fb4d645c-s44wt       2/2     Running     0          4m46s
cluster1-pgbouncer-65fb4d645c-v4s7w       2/2     Running     0          4m46s
cluster1-repo-host-0                      2/2     Running     0          4m46s
ps-operator-pg-operator-cb6d46bc8-ljc54   1/1     Running     0          5m14s
```

To connect to the cluster get the generated credentials from the Kubernetes secret:

```shell
PGBOUNCER_URI=$(kubectl get secret cluster1-pguser-cluster1 -o jsonpath='{.data.pgbouncer-uri}' | base64 --decode)
```

Then deploy a standalone container and pass the credentials to create a command prompt on the running cluster.

```shell
kubectl run -i --rm --tty pg-client --image=percona/percona-distribution-postgresql:19.0.1-2 --restart=Never -- psql $PGBOUNCER_URI
```

Run a SQL command to check the server version.

```sql
cluster1=> select version();
```

```text
                                                                        version
--------------------------------------------------------------------------------------------------------------------------------------------------------
 PostgreSQL 19.0 - Percona Server for PostgreSQL 19.0.1 on aarch64-unknown-linux-gnu, compiled by gcc (GCC) 14.2.1 20250110 (Red Hat 14.2.1-13), 64-bit
(1 row)
```


## Tidy Up

Delete the kind cluster and everything else should go with it.

```shell
kind delete cluster --name percona-pg
```

