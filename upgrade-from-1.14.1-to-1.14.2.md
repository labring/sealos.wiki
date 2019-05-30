1. 停止 kubelet
2. cd /root/kube/shell && sh init.sh
3. 修改生成的1.14.1生成的 kubeadm.conf 版本为1.14.2
4. kubeadm upgrade apply --config=kubeadm.yaml --force 
