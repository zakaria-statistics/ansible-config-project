# Kubernetes cluster with Ansible and kubeadm

Playbooks that turn plain Ubuntu machines into a Kubernetes cluster: one control plane and two workers, driven from a bastion.

```
 bastion (Ansible)
    │
    ├── 00_prep ──────────► swap off, kernel modules, sysctl      all nodes
    ├── 01_containerd ────► container runtime, systemd cgroups    all nodes
    ├── 02_kube_tools ────► kubeadm, kubelet, kubectl, pinned     all nodes
    ├── 10_cp_init ───────► kubeadm init, Calico, join command    control plane
    ├── 11_workers_join ──► kubeadm join                          workers
    └── 20_bastion_kubectl ► kubectl and kubeconfig                bastion
```

Versions are set in `group_vars/all.yml`: Kubernetes 1.30.4, Calico 3.27.3.

## Run it

1. Set your addresses, user and SSH key in `inventory.ini`.
2. Create the fact cache folder set in `ansible.cfg`. The join command and kubeconfig pass between playbooks through it.
3. Run the playbooks in order:

```bash
for p in 00_prep 01_containerd 02_kube_tools 10_cp_init 11_workers_join 20_bastion_kubectl; do
  ansible-playbook playbooks/$p.yml || break
done
kubectl get nodes
```

The file `lab` holds the check commands for each step.

## Limits

- One control plane, so the cluster has no high availability.
- SSH host key checking is off in `ansible.cfg`. Turn it on outside a lab.
- The fact cache holds the admin kubeconfig in plain text. Protect the folder and delete it afterwards.
- `90_export_kubeconfig` prints the admin kubeconfig on screen. Do not run it in a shared log.
