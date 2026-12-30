# Kubernetes CSI — Kiến trúc và Luồng hoạt động

Tài liệu kỹ thuật về kiến trúc, thành phần API, sidecar containers và các luồng vòng đời của **Container Storage Interface (CSI)** trong Kubernetes.

## Truy cập trực tuyến (GitHub Pages)

- **Giao diện tương tác (Phần 1: Thành phần + Phần 2: Sơ đồ luồng động):** https://chungtd203338.github.io/csi-guide/
- **Tài liệu Markdown (Phần 1):** [01-cac-thanh-phan-csi.md](./01-cac-thanh-phan-csi.md)

## Cấu trúc nội dung

1. **Phần 1 — Các thành phần của CSI**
   - Kiến trúc Out-of-Tree (GA v1.13), mô hình triển khai Controller Plugin (`Deployment`/`StatefulSet`) và Node Plugin (`DaemonSet`).
   - 10 đối tượng API (`StorageClass`, `PVC`, `PV`, `VolumeAttachment`, `CSIDriver`, `CSINode`, `CSIStorageCapacity`, `VolumeSnapshot`, `VolumeSnapshotContent`, `VolumeSnapshotClass`).
   - Abstraction Stack, vòng đời/phases, Access Modes, Reclaim Policies, Volume Binding Modes và Volume Modes.
   - K8s Core Controllers, 7 CSI Sidecar Containers (`github.com/kubernetes-csi`), ghi chú xác thực từ mã nguồn Go (annotation, finalizer, `allocatedResourceStatuses`).
   - 3 gRPC Services (`Identity`, `Controller`, `Node`), bảng đường dẫn socket/hostPath.
   - StatefulSets (`volumeClaimTemplates`, `persistentVolumeClaimRetentionPolicy`), `fsGroup`, `ResourceQuota` và bảng chẩn đoán lỗi.

2. **Phần 2 — Các luồng hoạt động (Hình động)**
   - 8 luồng kỹ thuật với chế độ **Sơ đồ Kiến trúc** và **Sơ đồ Tuần tự**: *Toàn trình chính*, *Đăng ký CSI*, *Tạo Volume*, *Gắn vào Node*, *Mount vào Pod*, *Mở rộng*, *Snapshot*, *Gỡ & Xóa*.
   - Hiển thị giao thức truyền tải (K8s REST/Watch, CSI gRPC Unix Socket, Storage API / Block I/O, Host OS Syscall), trạng thái đối tượng tại từng bước và đặc tả phương thức gRPC/REST.

## Nguồn tham khảo

- [Kubernetes Blog: Container Storage Interface (CSI) for Kubernetes GA](https://kubernetes.io/blog/2019/01/15/container-storage-interface-ga/)
- [GitHub: kubernetes-csi](https://github.com/kubernetes-csi)
- [Kubernetes CSI Documentation](https://kubernetes-csi.github.io/docs/)
- [Kubernetes Docs: Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes Storage: A Deep Dive (Hristo Stoychev)](https://medium.com/@h.stoychev87/kubernetes-storage-a-deep-dive-97c6600cb3e3)
