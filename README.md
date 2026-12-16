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

k3d khá giống kind, cần so sánh các điểm sau:

| Tiêu chí | kind | k3d | Cách đo |
|---|---|---|---|
| Thời gian tạo cụm | | (thường nhanh hơn) | `time <lệnh tạo cluster>` |
| RAM idle | | | `docker stats --no-stream` |
| Số pod hệ thống | | | `kubectl get pods -A` |
| Truy cập app từ Windows | `extraPortMappings` | port mapping (`-p`) | |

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

### Việc nên thử khi học k3s

- [ ] Cài k3s 1 node, chạy lại bài test nginx 3 replicas rồi xoá pod xem có tự tạo lại không
- [ ] Xem các pod hệ thống: `kubectl get pods -A` (so với kind/k3d)
- [ ] Tạo Service type `LoadBalancer` và xem ServiceLB xử lý thế nào
- [ ] Tạo Ingress và truy cập qua Traefik
- [ ] Thêm 1 agent node vào cụm
- [ ] Đo RAM idle (`free -h`) để so sánh với kind/k3d

---

## Cheat sheet kubectl

### Xem tài nguyên

| Lệnh | Ý nghĩa |
|---|---|
| `kubectl get <loại>` | Liệt kê tất cả tài nguyên loại đó trong namespace hiện tại |
| `kubectl get <loại> <tên>` | Xem một tài nguyên cụ thể |
| `kubectl describe <loại> <tên>` | Hiển thị chi tiết một tài nguyên |

### Ví dụ

```bash
kubectl get pods
kubectl get pods <pod-name>
kubectl describe pod <pod-name>
```
