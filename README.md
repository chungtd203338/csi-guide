# Kubernetes CSI Guide — Thành phần & Sơ đồ luồng động

Cẩm nang tương tác tiếng Việt giúp hiểu rõ kiến trúc **Container Storage Interface (CSI)** trong Kubernetes từ nền tảng đến thực chiến.

## Xem trực tiếp (GitHub Pages)

- **Trang tương tác đầy đủ (Phần 1 + Phần 2 hình động):** https://chungtd203338.github.io/csi-guide/
- **Ghi chú Markdown (Phần 1):** [01-cac-thanh-phan-csi.md](./01-cac-thanh-phan-csi.md)

## Nội dung gồm 2 phần

1. **Phần 1 · Các thành phần của CSI**
   - Lý do chuyển từ *In-Tree* sang *Out-of-Tree CSI* (mốc GA v1.13).
   - Mô hình triển khai chuẩn: **Controller Plugin** (`Deployment`/`StatefulSet`) & **Node Plugin** (`DaemonSet`).
   - 10 đối tượng API của K8s & CSI (`StorageClass`, `PVC`, `PV`, `VolumeAttachment`, `CSIDriver`, `CSINode`, `CSIStorageCapacity`, `VolumeSnapshot*`).
   - Kiến thức cốt lõi PV, PVC & Abstraction Stack (`Lifecycle`, `Phases`, `Access Modes`, `Reclaim Policy`, `Volume Binding Mode`, `Volume Mode`).
   - Các K8s Core Controllers & 7 CSI Sidecars (`external-provisioner`, `external-attacher`, `external-resizer`, `external-snapshotter`, `external-health-monitor`, `node-driver-registrar`, `livenessprobe`).
   - 3 gRPC Services (`Identity`, `Controller`, `Node`) & bảng tra cứu Socket / Host Paths trên Worker Node.
   - StatefulSets (`volumeClaimTemplates`, `persistentVolumeClaimRetentionPolicy`), `fsGroup`, `ResourceQuota` & cẩm nang Troubleshooting.

2. **Phần 2 · Các luồng hoạt động (Hình động)**
   - 8 luồng tương tác chạy bằng animation trên cả **Sơ đồ Kiến trúc** & **Sơ đồ Tuần tự**:
     *Toàn trình chính*, *Đăng ký CSI*, *Tạo Volume*, *Gắn vào Node*, *Mount vào Pod*, *Mở rộng*, *Snapshot*, *Gỡ & Xóa*.
   - Điều khiển phát/tạm dừng, bước trước/sau, tốc độ, trạng thái tài nguyên sống (`PVC`, `PV`, `VolumeAttachment`, `Pod`, `Host FS`, `Storage Disk`), chi tiết gRPC/REST & inspect từng service.

## Nguồn tham khảo chính thức

- [Kubernetes Blog: Container Storage Interface (CSI) for Kubernetes GA](https://kubernetes.io/blog/2019/01/15/container-storage-interface-ga/)
- [GitHub: kubernetes-csi](https://github.com/kubernetes-csi)
- [Kubernetes CSI Documentation](https://kubernetes-csi.github.io/docs/)
- [Kubernetes Docs: Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Medium: Kubernetes Storage: A Deep Dive (Hristo Stoychev)](https://medium.com/@h.stoychev87/kubernetes-storage-a-deep-dive-97c6600cb3e3)
