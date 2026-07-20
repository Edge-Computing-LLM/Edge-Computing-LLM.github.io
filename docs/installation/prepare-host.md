# Prepare Ubuntu

This page describes the contract expected by the project; it is not a generic
NVIDIA driver installer. Use the distribution and NVIDIA documentation for the
host driver, then let the project configure Kubernetes integration.

## 1. Stabilize the host

- Apply planned OS updates and reboot before cluster changes.
- Disable conflicting third-party container runtime customizations.
- Keep system time synchronized.
- Reserve disk space for k3s/containerd and the local-path provisioner.
- Record the intended node address and network interface privately.

## 2. Verify the driver

~~~bash
nvidia-smi
lsmod | grep '^nvidia'
~~~

The host command must work before GPU Operator troubleshooting begins. The CUDA
version shown by `nvidia-smi` is the maximum driver capability, not proof that a
CUDA toolkit is installed on the host.

## 3. Verify k3s and networking

~~~bash
sudo systemctl status k3s --no-pager
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl get --raw='/readyz?verbose'
~~~

If the host address changed after k3s installation, the node object and k3s
service arguments can disagree. Correct the k3s node address using the intended
interface/address, restart k3s during a maintenance window, and re-run the
readiness checks. Never paste a real host address into a public issue.

## 4. Preserve a clean baseline

~~~bash
kubectl get all -A
helm list -A
kubectl get storageclass
kubectl get pvc -A
~~~

Save only a private operational snapshot. Public evidence should record pass/fail
facts and component versions, not raw object dumps.

## k3s packaged components

CoreDNS, metrics-server, and local-path-provisioner are normal k3s components.
They are not Helm releases from this project. Disabling optional packaged
components such as Traefik is a host policy choice; document it before assuming
Ingress is available.
