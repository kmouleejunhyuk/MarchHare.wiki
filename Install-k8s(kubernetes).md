# k8s(kubernetes) 설치
<img src="https://user-images.githubusercontent.com/66052001/203072035-2c7c0b4f-47ac-4867-8602-f6c7eea1fb23.png" width="50%" height="50%"></img>

### 0. VM setting
- 각각을 master node / worker1 node / worker2 node로 지정한다.
- 위 그림과 같이 cluster에 NAT network를 설정하고, 각 노드에 고정 ip를 설정한다. (DHCP 사용 가능 / 각 노드의 Netmask = 255.255.255.0 / Gateway = 10.0.1.1)
- 추후 cidr 설정에는 10.0.1.0/24로 설정
  - NAT network : NAT(Network Address Translation)은 사설 IP를 공인 IP로 변경에 필요한 주소 변환 서비스   풀어 설명하자면 라우터(router)등의 장비를 사용하여 다수의 사설 IP(private IP)를 하나의 공인 IP(public IP) 주소로 변환하는 기술
- 모든 설치는 root로 진행하는 편이 정신건강에 이롭다

### 1. docker install
```bash
sudo apt-get update
sudo dpkg --configure -a
sudo apt-get install -y ca-certificates curl gnupg lsb-release
```
```bash
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
docker 확인
```bash
sudo docker run hello-world
```

### 2. kubernetes install
2-1. pre-setting
- swap off
  ```bash
  sudo sed -i -e '/swap.img/d' /etc/fstab
  ```
- Traffic setup
  이 모듈을 로드하면 브릿지를 통과하는 트래픽이 netfilter(iptables)를 거치도록 활성화된다.
  ```bash
  cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
  br_netfilter
  EOF
  ```
  ```bash
  cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
  net.bridge.bridge-nf-call-ip6tables=1
  net.bridge.bridge-nf-call-iptables=1
  EOF
  sudo sysctl --system
  ```
- 방화벽 해제
  ```bash
  sudo systemctl stop firewalld
  sudo systemctl disable firewalld
  ```
2-2. k8s install(kubelet, kubeadm, kubectl)
```bash
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg
echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
```
```bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

2-3 잘 켜졌는지 체크
```
systemctl status kubelet (kubeadm init 이전에는 실행 불가)
```

case report 
* 만약 kubelet이 정상적으로 작동하지 않는다면 `journalctl -xeu kubelet` 로 로그를 확인 후 조치한다.
* `unknown service runtime.v1alpha2.RuntimeService"` 오류 발생 시 `containerd config default > /etc/containerd/config.toml` 수행 후 containerd 재시작


### 3. systemd - cgroup   
kubernetes 1.22버전부터는 systemd와 cgroup을 맞춰줘야 함
설치한 OS의 cgroup 기본 관리자인 systemd와 docker, kubelet의
cgoupfs 관리가 별개로 작동하는 혼란을 방지하기 위해 systemd로 통합해주는 과정이다.
```bash
sudo mkdir /etc/docker (이미 있으면 생략)
cat <<EOF | sudo tee /etc/docker/daemon.json
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
EOF
sudo systemctl enable docker
sudo systemctl daemon-reload
sudo systemctl restart docker
```
```bash
sudo docker info | grep -i cgroup

Cgroup Driver: systemd
Cgroup Version: 1
```
```bash
sudo systemctl start kubelet
sudo systemctl enable kubelet
```

### 4. Create a cluster with kubeadm
4-1. Initialize your control-plane node   
a) swap off
  ```bash
  sudo swapoff -a
  ```
b) [ERROR CRI]: container runtime is not running 발생 시
  ```bash
  sudo nano /etc/containerd/config.toml
  disabled_plugins 항목에서 CRI 제거
  sudo systemctl restart containerd
  ```
```bash
sudo kubeadm init --ignore-preflight-errors=all --pod-network-cidr=your_network_cidr
# network_cidr: must not conflict your network prefix(if your network ip starts with 192.168.0.x, then 192.168.n.0/16 where n is not 0)

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

kubectl get nodes

NAME                STATUS     ROLES           AGE   VERSION
master-virtualbox   NotReady   control-plane   54m   v1.25.3
```

4-2. Install a Pod network add-on(CNI)
container network 설치(weave, Callico, Flannel 등) [추가 설명 링크]
```bash
# Flannel install
# WARNING: no Worker node should be connected
wget https://github.com/coreos/flannel/raw/master/Documentation/kube-flannel.yml
(edit kube-flannel.yml net-conf part to your cidr)
sudo kubectl apply -f kube-flannel.yml

sudo kubectl get pods -n kube-system -o wide

NAME                STATUS   ROLES           AGE     VERSION
master-virtualbox   Ready    control-plane   6m36s   v1.25.3
```

### 5. worker node join
a) swap off
  ```bash
  sudo swapoff -a
  ```
b) [ERROR CRI]: container runtime is not running 발생 시
  ```bash
  sudo nano /etc/containerd/config.toml
  disabled_plugins 항목에서 CRI 제거
  sudo systemctl restart containerd
  ```
```bash
sudo kubeadm join 10.0.1.4:6443 --token {master node initialize 시 발행받은 token} --discovery-token-ca-cert-hash {master node initialize 시 발행받은 hash}
```

### 6. master node 확인
```bash
sudo kubectl get nodes -o wide
```

# k8s(kubernetes) dashboard run in master
```
https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/ 참조(버젼 다르면 unlikely to pool image)
(pod가 hang인 것 같다면: kubectl describe po kubernetes-dashboard-6db586b496-zf8k2 -n kubernetes-dashboard)
```
create serviceaccount(SA) in master
```
cat <<EOF | sudo tee kubernetes-dashboard-rbac.yaml
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
EOF

kubectl apply -f kubernetes-dashboard-rbac.yaml
```
토큰 발급 후 SSH proxy 접속
```
#master
kubectl -n kubernetes-dashboard create token admin-user
kubectl port-forward -n kubernetes-dashboard service/kubernetes-dashboard 8080:443

#in local(dashboard를 띄울 pc)
ssh -L 12345:localhost:8080 user@ip_address_to_master
# https://localhost:12345로 접속
```
