# command to reset a node k8s
```bash
sudo kubeadm reset -f && sudo rm -rf /etc/kubernetes /etc/cni/net.d /var/lib/cni /var/lib/etcd /var/lib/kubelet/pods && sudo ip -o link show | awk -F': ' '/cilium|lxc/{print $2}' | xargs -r -I{} sudo ip link del {} && sudo reboot
```
