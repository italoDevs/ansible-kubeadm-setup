# Kubernetes Cluster Automation with Ansible

## 📌 Objective
Automate the installation of a Kubernetes cluster using kubeadm with Ansible.

Cluster setup:
- 1 Control Plane
- 2 Worker Nodes

## 🛠️ Technologies
- Ansible
- Kubernetes (kubeadm)
- Ubuntu 22.04
- VirtualBox / Vagrant (for local lab)
- Shell scripts

## 📂 Project Structure\

## 🚀 How to Run

Start the Vagrant VMs:

```bash
vagrant up

 Run the Ansible playbook:
ansible-playbook -i inventory/hosts.ini playbooks/kubeadm-setup.yml

 Verify cluster nodes:
kubectl get nodes