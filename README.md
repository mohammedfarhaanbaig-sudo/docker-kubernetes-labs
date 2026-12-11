# Docker and Kubernetes Labs

Hands-on learning labs I ran myself on AWS EC2 while building DevOps
foundations alongside my cloud operations role. Framed honestly: these
are practice labs, not production platform work.

## Docker

Practised on EC2 instances:

- Images and containers: `docker pull`, `docker run`, `docker ps`,
  `docker images`, `docker stop/start/rm`, `docker rmi`
- Port publishing: `docker run -d -p 8080:80 nginx`, verified from the
  browser and with `docker port`
- Building images from a `Dockerfile` (see [Dockerfile](Dockerfile))
- Volumes for persistent data: `docker volume create`, `-v` mounts,
  inspecting what survives container removal
- Inspecting changes: `docker diff`, `docker inspect`, `docker logs`
- Copying files in and out: `docker cp`

## Kubernetes

Built a real 3-node cluster with `kubeadm` on AWS EC2 (one control
plane, two workers), joined the workers with the kubeadm join command,
and verified node status with `kubectl get nodes`.

Labs run on that cluster:

- Pods, Labels and selectors, ReplicationControllers
- Deployments and rollouts: `kubectl rollout status/history/undo`
  (see [deployment.yaml](deployment.yaml))
- Services: ClusterIP and NodePort exposure
- ConfigMaps and Secrets for configuration
- PersistentVolumes and PersistentVolumeClaims
- Liveness and readiness probes
- Namespaces, resource requests/limits and ResourceQuota
- Horizontal Pod Autoscaler, Jobs and CronJobs
- Helm: chart install, upgrade and rollback
- RBAC basics: Roles, RoleBindings, ServiceAccounts

## Next steps

Ingress, network policies, StorageClasses, and a structured
troubleshooting method for CrashLoopBackOff and ImagePullBackOff.
