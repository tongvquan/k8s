# Kubernetes (k8s) – Ghi chú học tập

## Tổng quan các bản phân phối K8s local

| Công cụ | Mô tả |
|---|---|
| **k3s** | Bản gọn nhẹ hơn của K8s gốc |
| **kind** | Chạy K8s gốc bên trong Docker container |
| **k3d** | Giống kind, nhưng chạy **k3s** bên trong Docker container |
| **minikube** | Chạy K8s gốc trong máy ảo / Docker |
| **MicroK8s** | Bản K8s tối ưu cho hệ sinh thái Ubuntu |

## Thứ tự tìm hiểu

```
Docker Desktop K8s → kind → k3d → k3s → minikube → MicroK8s → kubeadm
```

- [x] 1. Docker Desktop K8s
- [x] 2. kind
- [ ] 3. k3d
- [ ] 4. k3s
- [ ] 5. minikube
- [ ] 6. MicroK8s
- [ ] 7. kubeadm

---

## 1. Docker Desktop K8s

- Tạo cụm K8s trực tiếp trên Docker Desktop, type là **kind**, hiện đang để **2 node**.

### Chạy test

**Bước 1:** Tạo deployment nginx với 3 pod

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

**Bước 2:** Xoá 1 pod để kiểm tra cơ chế tự phục hồi

```bash
kubectl delete pod <pod-name>
```

**Kết quả:** Pod bị xoá được tạo lại ngay ✅

---

## 2. kind

- Bản chất giống Docker Desktop K8s (type kind), nhưng **tự cấu hình** cụm và các node qua file config.
- Cấu hình **deployment** và **service** bằng file YAML (sửa trong file), **không** dùng lệnh nhanh như:
  - `kubectl create deployment nginx --image=nginx --replicas=3`
  - `kubectl expose deployment nginx --type=NodePort --port=80`

---

## 3. k3d

- Thuật ngữ: **control plane = server**, **worker node = agent**.

### Tạo cluster

```bash
k3d cluster create <cluster-name> --servers 1 --agents 1 -p "<HOST_PORT>:<CONTAINER_PORT>@loadbalancer"
```

### So sánh k3d với kind

- k3d khá giống kind
- Là bản k8s được thu gọn, nhưng mỗi node là 1 container
- Các lệnh cũng dùng kubectl tương tự kind

---

## 4. k3s

### k3s là gì?

- Bản phân phối Kubernetes **gọn nhẹ**, được CNCF chứng nhận (conformant) nên vẫn dùng `kubectl`, YAML, Helm... như K8s thường.
- Đóng gói thành **1 file binary duy nhất** (khoảng vài chục MB), cài và chạy rất nhanh.
- Phù hợp cho: edge, IoT, Raspberry Pi, CI, môi trường dev/test, VPS nhỏ.
- Khác với kind/k3d/minikube: k3s **không phải công cụ dựng cụm trong Docker/VM**, mà là K8s chạy **trực tiếp trên OS Linux** (như một service `systemd`).

### Điểm khác so với K8s gốc

| Thành phần | K8s gốc | k3s |
|---|---|---|
| Datastore | etcd | **SQLite** mặc định (có thể đổi sang etcd nhúng, MySQL, PostgreSQL) |
| Container runtime | tuỳ chọn (containerd, CRI-O...) | **containerd** đi kèm sẵn |
| Mạng (CNI) | tự cài | **Flannel** đi kèm sẵn |
| Ingress | tự cài | **Traefik** đi kèm sẵn |
| LoadBalancer | cần cloud/MetalLB | **ServiceLB** (Klipper) đi kèm sẵn |
| Storage | tự cài | **local-path-provisioner** đi kèm sẵn |
| Các thành phần control plane | nhiều process riêng | gộp chung vào 1 process |

> Lưu ý: các thành phần đi kèm mặc định có thể thay đổi theo phiên bản, nên kiểm tra tài liệu chính thức của k3s khi dùng bản mới.

### Thuật ngữ

- **server**: node chạy control plane (tương tự k3d gọi là server).
- **agent**: node worker.

### Cài đặt (Linux)

**Cài server (1 node):**

```bash
curl -sfL https://get.k3s.io | sh -
```

**Kiểm tra:**

```bash
sudo systemctl status k3s
sudo k3s kubectl get nodes
```

- File kubeconfig nằm ở `/etc/rancher/k3s/k3s.yaml`.
- Muốn dùng `kubectl` thường mà không cần `sudo`:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
```

### Thêm agent (worker node) vào cụm

**Bước 1:** Lấy token trên server

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

**Bước 2:** Chạy trên máy agent

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER_IP>:6443 K3S_TOKEN=<TOKEN> sh -
```

**Bước 3:** Kiểm tra trên server

```bash
kubectl get nodes
```

<img width="1754" height="883" alt="image" src="https://github.com/user-attachments/assets/aaf3389b-7ef9-4ba1-8a1f-b77e1a88c93b" />


### Gỡ cài đặt

```bash
# Trên server
/usr/local/bin/k3s-uninstall.sh

# Trên agent
/usr/local/bin/k3s-agent-uninstall.sh
```

### Chạy trên Windows

- k3s chỉ chạy native trên Linux, nên trên Windows cần chạy qua **WSL2** hoặc **máy ảo (VM)**.
- Nếu chỉ muốn thử k3s trên Windows nhanh gọn, dùng **k3d** (k3s chạy trong Docker) sẽ tiện hơn.


---

## 5. minikube
 
### minikube là gì?
 
- Công cụ chính thức của dự án Kubernetes để chạy cụm K8s **gốc** trên máy local, dùng để học và dev/test.
- Chạy K8s trong **máy ảo (VM)** hoặc **Docker container**, tuỳ chọn qua **driver**.
- Mặc định tạo cụm **1 node** (vừa là control plane vừa chạy workload), có thể tạo nhiều node bằng `--nodes`.
- Tự động cấu hình context cho `kubectl` sau khi `minikube start`.
 
### Driver
 
| Driver | Ghi chú |
|---|---|
| **docker** | Phổ biến nhất, nhẹ, chạy được trên Windows/macOS/Linux |
| **hyperv** | VM trên Windows (cần bật Hyper-V) |
| **virtualbox** | VM đa nền tảng |
| **kvm2** | VM trên Linux |
| **podman** | Thay thế Docker |

### Cài đặt
 
**Windows:**
 
```bash
winget install Kubernetes.minikube
```
 
**Linux:**
 
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```
 
**Kiểm tra:**
 
```bash
minikube version
```
 
### Tạo và quản lý cluster
 
**Tạo cluster 1 node:**
 
```bash
minikube start --driver=docker
```
 
**Tạo cluster nhiều node (1 control plane + 1 worker):**
 
```bash
minikube start --driver=docker --nodes 2
```
 
**Kiểm tra:**
 
```bash
minikube status
kubectl get nodes
```
 
- Tên node: `minikube` (control plane), `minikube-m02` (worker)...
 
| Lệnh | Ý nghĩa |
|---|---|
| `minikube start` | Khởi động cluster (tạo mới nếu chưa có) |
| `minikube stop` | Dừng cluster, giữ lại dữ liệu |
| `minikube delete` | Xoá cluster |
| `minikube delete --all` | Xoá tất cả cluster |
| `minikube ssh` | SSH vào node |
| `minikube dashboard` | Mở Kubernetes Dashboard trên trình duyệt |
| `minikube node add` | Thêm node vào cụm đang chạy |
| `minikube image load <image>` | Nạp image local vào cụm (không cần push registry) |
 
### Truy cập service từ bên ngoài
 
**Chạy test:**
 
```bash
kubectl create deployment nginx --image=nginx --replicas=3
kubectl expose deployment nginx --type=NodePort --port=80
```
 
** Lấy URL của service
 
```bash
minikube service nginx --url
```
 
### So sánh minikube với kind / k3d / k3s
 
| | kind | k3d | k3s | minikube |
|---|---|---|---|---|
| Bản K8s | Gốc | k3s (gọn nhẹ) | k3s (gọn nhẹ) | Gốc |
| Chạy trên | Docker | Docker | Trực tiếp trên Linux | VM / Docker |
| Dashboard | Tự cài | Tự cài | Tự cài | **`minikube dashboard`** |
| Độ nặng | Nhẹ | Nhẹ | Rất nhẹ | Nặng |
 
### So sánh chi tiết minikube với k3d
 
| Tiêu chí | minikube | k3d |
|---|---|---|
| Bản K8s bên trong | K8s **gốc** (upstream) | **k3s** (bản gọn nhẹ) |
| Môi trường chạy | VM hoặc Docker (nhiều driver) | Chỉ Docker |
| Mỗi node là | 1 VM hoặc 1 container (tuỳ driver) | 1 container |
| Tốc độ tạo cụm | Chậm hơn (vài chục giây → vài phút) | Nhanh (thường dưới ~30 giây) |
| Tài nguyên | Nặng hơn | Nhẹ hơn |
| Thuật ngữ node | control plane / worker | server / agent |
| Tạo nhiều node | `--nodes 2` | `--servers 1 --agents 1` |
| Nhiều cluster | Profile (`-p <tên>`) | Mỗi cluster có tên riêng (`k3d cluster create <tên>`) |
| Mở port ra ngoài | `minikube service` / `minikube tunnel` | `-p "8080:80@loadbalancer"` ngay lúc tạo cụm |
| Dashboard | `minikube dashboard` | Tự cài |
| Nạp image local | `minikube image load <image>` | `k3d image import <image> -c <cluster>` |
 
**Khi nào chọn minikube:**
 
- Muốn môi trường sát K8s gốc nhất, học các thành phần chuẩn.
- Cần chạy bằng VM thay vì Docker.
 
**Khi nào chọn k3d:**
 
- Cần tạo/xoá cụm nhanh, chạy trên máy yếu hoặc trong CI.
- Cần nhiều cluster cùng lúc mà không tốn nhiều RAM.
- Muốn mở port ra localhost đơn giản, không cần tunnel.
 
---

---

## 5. minikube
 
### minikube là gì?
 
- Công cụ chính thức của dự án Kubernetes để chạy cụm K8s **gốc** trên máy local, dùng để học và dev/test.
- Chạy K8s trong **máy ảo (VM)** hoặc **Docker container**, tuỳ chọn qua **driver**.
- Mặc định tạo cụm **1 node** (vừa là control plane vừa chạy workload), có thể tạo nhiều node bằng `--nodes`.
- Tự động cấu hình context cho `kubectl` sau khi `minikube start`.
 
### Driver
 
| Driver | Ghi chú |
|---|---|
| **docker** | Phổ biến nhất, nhẹ, chạy được trên Windows/macOS/Linux |
| **hyperv** | VM trên Windows (cần bật Hyper-V) |
| **virtualbox** | VM đa nền tảng |
| **kvm2** | VM trên Linux |
| **podman** | Thay thế Docker |

### Cài đặt
 
**Windows:**
 
```bash
winget install Kubernetes.minikube
```
 
**Linux:**
 
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```
 
**Kiểm tra:**
 
```bash
minikube version
```
 
### Tạo và quản lý cluster
 
**Tạo cluster 1 node:**
 
```bash
minikube start --driver=docker
```
 
**Tạo cluster nhiều node (1 control plane + 1 worker):**
 
```bash
minikube start --driver=docker --nodes 2
```
 
**Kiểm tra:**
 
```bash
minikube status
kubectl get nodes
```
 
- Tên node: `minikube` (control plane), `minikube-m02` (worker)...
 
| Lệnh | Ý nghĩa |
|---|---|
| `minikube start` | Khởi động cluster (tạo mới nếu chưa có) |
| `minikube stop` | Dừng cluster, giữ lại dữ liệu |
| `minikube delete` | Xoá cluster |
| `minikube delete --all` | Xoá tất cả cluster |
| `minikube ssh` | SSH vào node |
| `minikube dashboard` | Mở Kubernetes Dashboard trên trình duyệt |
| `minikube node add` | Thêm node vào cụm đang chạy |
| `minikube image load <image>` | Nạp image local vào cụm (không cần push registry) |
 
### Truy cập service từ bên ngoài
 
**Chạy test:**
 
```bash
kubectl create deployment nginx --image=nginx --replicas=3
kubectl expose deployment nginx --type=NodePort --port=80
```
 
** Lấy URL của service
 
```bash
minikube service nginx --url
```

---

## 6. MicroK8s

### Cài đặt (Linux / Ubuntu)

```bash
sudo snap install microk8s --classic
sudo usermod -a -G microk8s $USER
```

**Kiểm tra:**

```bash
microk8s status --wait-ready
microk8s kubectl get nodes

alias kubectl='microk8s kubectl'
```

### Add-on

```bash
microk8s status                 # xem add-on đang bật/tắt
microk8s enable dns
microk8s enable hostpath-storage
microk8s enable ingress
microk8s enable dashboard
microk8s enable metrics-server
microk8s enable registry
microk8s disable <tên>
```

| Add-on | Chức năng |
|---|---|
| `dns` | CoreDNS, resolve tên Service |
| `ingress` | NGINX Ingress Controller |
| `dashboard` | Kubernetes Dashboard (truy cập bằng `microk8s dashboard-proxy`) |
| `metrics-server` | Cho `kubectl top`, HPA |
| `registry` | Registry local tại `localhost:32000` |

### Thêm node vào cụm

**Bước 1:** Trên node chính, tạo lệnh join

```bash
microk8s add-node
```

- Lệnh in ra các dòng `microk8s join <IP>:25000/<token>...`.
- Mỗi token chỉ dùng được **1 lần**, muốn thêm node nữa thì chạy lại `add-node`.

**Bước 2:** Chạy lệnh join đó trên máy mới (đã cài MicroK8s)

```bash
microk8s join <IP>:25000/<token>
```

- Muốn node chỉ làm worker (không chạy control plane): thêm cờ `--worker`.

**Bước 3:** Kiểm tra

```bash
microk8s kubectl get nodes
```

- Khi có từ **3 node** chạy control plane trở lên, cụm tự bật **HA** (Dqlite chọn leader).

### Các lệnh quản lý

| Lệnh | Ý nghĩa |
|---|---|
| `microk8s start` | Khởi động MicroK8s |
| `microk8s stop` | Dừng MicroK8s |
| `microk8s status` | Xem trạng thái và add-on |
| `microk8s kubectl ...` | Chạy kubectl đi kèm |
| `microk8s config` | In kubeconfig |
| `microk8s inspect` | Thu thập log, chẩn đoán lỗi |
| `microk8s reset` | Đưa cụm về trạng thái ban đầu |
| `microk8s leave` | Node rời khỏi cụm |
| `microk8s remove-node <tên>` | Xoá node khỏi cụm (chạy trên node chính) |
| `microk8s ctr ...` | Thao tác với containerd (xem/nạp image) |

### Truy cập service từ bên ngoài

```bash
kubectl create deployment nginx --image=nginx --replicas=3
kubectl expose deployment nginx --type=NodePort --port=80
kubectl get svc
```

- Truy cập qua `http://<IP-node>:<NodePort>`.
- Với MicroK8s chạy trong VM (Multipass), IP node là IP của VM (`multipass list`).

### Gỡ cài đặt

```bash
sudo snap remove microk8s --purge
```

### So sánh MicroK8s với k3s

| Tiêu chí | k3s | MicroK8s |
|---|---|---|
| Bản K8s | Gọn nhẹ (cắt bớt) | Sát upstream |
| Cài đặt | Script `curl \| sh` | **snap** |
| Chạy trên | Trực tiếp trên Linux | Trực tiếp trên Linux |
| Datastore | SQLite (mặc định) | Dqlite |
| CNI mặc định | Flannel | Calico |
| Ingress mặc định | Traefik (có sẵn) | NGINX (bật bằng add-on) |
| Thành phần bổ sung | Đi kèm sẵn một số | Bật/tắt bằng **add-on** |
| Thêm node | Token + `K3S_URL` | `add-node` + `join` |
| Độ nặng | Rất nhẹ | Nhẹ (nặng hơn k3s một chút) |

**Khi nào chọn MicroK8s:**

- Dùng Ubuntu, quen hệ snap.
- Muốn bật nhanh các thành phần (ingress, registry, metallb, observability...) bằng 1 lệnh.
- Muốn cụm sát K8s gốc nhưng vẫn gọn nhẹ.

---
## 7. kubeadm

### kubeadm là gì?

- Công cụ chính thức của dự án Kubernetes để **khởi tạo (bootstrap) một cụm K8s gốc** theo cách chuẩn, dùng cho cả học tập lẫn production.
- Khác với kind/k3d/minikube/MicroK8s: kubeadm **không đóng gói sẵn mọi thứ**. Bạn tự chuẩn bị máy, tự cài container runtime, tự chọn CNI. Đổi lại, bạn thấy rõ từng thành phần của K8s được dựng ra sao.
- Cần **ít nhất 2 máy** (VM hoặc máy thật) để giống thực tế: 1 control plane + 1 worker. Có thể dựng VM bằng Multipass, VirtualBox, Vagrant...
- kubeadm chỉ lo **dựng và nâng cấp cụm**, không lo provisioning máy, không cài CNI, không cài addon.

### Các thành phần cần tự cài

| Thành phần | Vai trò |
|---|---|
| **containerd** (hoặc CRI-O) | Container runtime |
| **kubelet** | Agent chạy trên mọi node, chạy dưới dạng service `systemd` |
| **kubeadm** | Công cụ dựng cụm |
| **kubectl** | CLI làm việc với cụm |
| **CNI plugin** | Mạng Pod (Calico, Flannel, Cilium...), **bắt buộc cài sau `init`**, nếu chưa có thì node `NotReady` |

### Điều kiện chuẩn bị (trên TẤT CẢ node)

- Linux (Ubuntu/Debian/RHEL...), tối thiểu 2 CPU, 2GB RAM.
- Hostname và MAC/product_uuid **không trùng** giữa các node, các node ping được nhau.
- **Tắt swap** (kubelet mặc định không chạy khi bật swap).
- Mở các port cần thiết (control plane: `6443`, `2379-2380`, `10250`...; worker: `10250`, `30000-32767`).

**Tắt swap:**

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab    # tắt vĩnh viễn
```

**Bật module kernel và cấu hình mạng:**

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

### Cài đặt (Ubuntu/Debian, làm trên TẤT CẢ node)

**Bước 1:** Cài containerd và bật `SystemdCgroup`

```bash
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

**Bước 2:** Cài kubeadm, kubelet, kubectl (thay `v1.xx` bằng phiên bản muốn dùng)

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.xx/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.xx/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl    # chặn tự nâng cấp ngoài ý muốn
```

> Lưu ý: repo và các bước cài có thể thay đổi theo phiên bản, nên đối chiếu với trang "Installing kubeadm" trên kubernetes.io khi cài thật.

### Khởi tạo control plane (chỉ trên node control plane)

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

- `--pod-network-cidr` là dải IP cấp cho Pod, **không được trùng** với dải mạng của node, và phải khớp với CNI sẽ cài (Calico mặc định `192.168.0.0/16`, Flannel mặc định `10.244.0.0/16`).
- Lệnh này làm: kiểm tra điều kiện (preflight), sinh chứng chỉ, tạo kubeconfig, chạy các thành phần control plane, cài CoreDNS và kube-proxy.
- Cuối output có sẵn lệnh `kubeadm join ...`, **nhớ copy lại**.

**Cấu hình kubectl (không cần sudo):**

```bash
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

**Cài CNI (bắt buộc):**

```bash
kubectl apply -f <file-manifest-của-CNI>    # lấy theo tài liệu của Calico/Flannel/Cilium
kubectl get nodes                            # node chuyển từ NotReady sang Ready
kubectl get pods -n kube-system              # CoreDNS chạy được sau khi có CNI
```

### Thêm worker vào cụm

**Chạy trên máy worker** (lệnh lấy từ output của `kubeadm init`):

```bash
sudo kubeadm join <SERVER_IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

**Kiểm tra trên control plane:**

```bash
kubectl get nodes
```

- Token mặc định **hết hạn sau 24 giờ**. Tạo lại lệnh join:

```bash
kubeadm token create --print-join-command
```

### Bên trong cụm kubeadm (phần đáng học nhất)

- Các thành phần control plane chạy dưới dạng **static pod**, file định nghĩa nằm ở `/etc/kubernetes/manifests/`:
  - `kube-apiserver.yaml`, `kube-controller-manager.yaml`, `kube-scheduler.yaml`, `etcd.yaml`
- **kubelet** đọc thư mục này và tự chạy các pod đó. Đây là cách K8s "tự dựng chính nó".
- Thử: `kubectl get pods -n kube-system` để thấy các pod control plane, rồi `cat /etc/kubernetes/manifests/kube-apiserver.yaml` để đọc cờ cấu hình thật.
- Chứng chỉ và kubeconfig nằm ở `/etc/kubernetes/pki/` và `/etc/kubernetes/*.conf`.
- Dữ liệu etcd nằm ở `/var/lib/etcd`.
- Log kubelet: `sudo journalctl -u kubelet -f` (rất hữu ích khi debug node không lên).

### Các lệnh thường dùng

| Lệnh | Ý nghĩa |
|---|---|
| `kubeadm init` | Khởi tạo control plane |
| `kubeadm join` | Thêm node vào cụm |
| `kubeadm token list` | Xem các token đang có |
| `kubeadm token create --print-join-command` | Tạo lại lệnh join |
| `kubeadm certs check-expiration` | Xem hạn chứng chỉ (mặc định **1 năm**) |
| `kubeadm certs renew all` | Gia hạn chứng chỉ |
| `kubeadm upgrade plan` | Xem các phiên bản có thể nâng cấp |
| `kubeadm upgrade apply <version>` | Nâng cấp control plane |
| `kubeadm reset` | Gỡ cấu hình K8s khỏi node |

### Nâng cấp cụm (tổng quan)

1. Nâng `kubeadm` trên control plane, chạy `kubeadm upgrade plan` rồi `kubeadm upgrade apply <version>`.
2. `kubectl drain <node> --ignore-daemonsets` để di tản pod khỏi node.
3. Nâng `kubelet` và `kubectl`, restart kubelet.
4. `kubectl uncordon <node>` để cho node nhận pod lại.
5. Lặp lại với từng worker, **mỗi lần nâng 1 minor version** (không nhảy cóc).

### Cụm HA (tổng quan)

- Cần **nhiều control plane** (thường 3) và một **load balancer** đứng trước các API server (endpoint chung).
- Khởi tạo với `kubeadm init --control-plane-endpoint "<LB>:6443" --upload-certs`, các control plane khác join bằng `--control-plane`.
- etcd có 2 mô hình: **stacked** (etcd chạy chung node với control plane) hoặc **external** (etcd cụm riêng).
- Nên **backup etcd** định kỳ (`etcdctl snapshot save`).

### Gỡ cài đặt / làm lại từ đầu

```bash
sudo kubeadm reset
sudo rm -rf /etc/cni/net.d $HOME/.kube/config
```

- `kubeadm reset` không dọn sạch rule iptables, nếu cần thì tự dọn hoặc khởi động lại máy.

### Lỗi thường gặp

| Hiện tượng | Nguyên nhân thường gặp |
|---|---|
| `kubeadm init` báo lỗi preflight về swap | Chưa tắt swap |
| Node `NotReady` | Chưa cài CNI, hoặc CNI lỗi |
| CoreDNS `Pending` | Chưa có CNI |
| kubelet crash liên tục | `SystemdCgroup` chưa bật trong containerd (lệch cgroup driver) |
| `join` báo token invalid | Token hết hạn, tạo lại bằng `--print-join-command` |
| Pod không gọi được nhau | `--pod-network-cidr` không khớp CNI, hoặc trùng dải mạng node |
| `kubectl` báo connection refused | Chưa copy `admin.conf` vào `~/.kube/config` |

### So sánh kubeadm với các công cụ khác

| | kind / k3d / minikube | k3s | MicroK8s | kubeadm |
|---|---|---|---|---|
| Bản K8s | Gốc / k3s | k3s | Sát upstream | **Gốc (upstream)** |
| Cài đặt | 1 lệnh | 1 lệnh | 1 lệnh (snap) | **Nhiều bước thủ công** |
| Container runtime | Có sẵn | Có sẵn | Có sẵn | **Tự cài** |
| CNI | Có sẵn | Có sẵn | Có sẵn | **Tự cài** |
| Ingress/Storage/LB | Tuỳ công cụ | Có sẵn | Add-on | **Tự cài hết** |
| Cần mấy máy | 1 (giả lập node) | 1 trở lên | 1 trở lên | **Nên 2 máy trở lên** |
| Mục đích | Học, dev, CI | Edge, nhẹ | Ubuntu, dev, edge | **Hiểu sâu, production tự quản** |

**Khi nào chọn kubeadm:**

- Muốn hiểu K8s được dựng như thế nào, luyện thi CKA/CKS.
- Tự dựng cụm production trên server/VM của mình, kiểm soát hoàn toàn từng thành phần.

**Khi nào không nên:**

- Chỉ cần chạy nhanh để học lệnh hoặc test (dùng kind/k3d/minikube).
- Không muốn tự lo nâng cấp, chứng chỉ, backup etcd (cân nhắc dịch vụ managed như EKS/GKE/AKS).
## Cheat sheet kubectl

### Xem tài nguyên

| Lệnh | Ý nghĩa |
|---|---|
| `kubectl get <loại>` | Liệt kê tất cả tài nguyên loại đó trong namespace hiện tại, thêm -o wide để xem mở rộng hơn |
| `kubectl get <loại> <tên>` | Xem một tài nguyên cụ thể |
| `kubectl describe <loại> <tên>` | Hiển thị chi tiết một tài nguyên |
| `kubectl logs <tên pod>` | Hiển thị logs của pod |
| `kubectl exec -it <tên pod> -- /bin/bash` | Tương tự như docker exec, bật mode để thực thi câu lệnh bên trong docker container |
| `kubectl apply -f/-k <tên file>` | Tạo mới hoặc cập nhật cấu hình của các tài nguyên trong Kubernetes thông qua tệp định nghĩa |

### Ví dụ

```bash
kubectl get pods
kubectl get pods <pod-name>
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
kubectl apply -f <file-name>
kubectl apply -k <folder-name>
```
