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
