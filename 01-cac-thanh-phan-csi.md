# Phần 1: Các thành phần của Kubernetes CSI

> Tài liệu tham khảo chính thức:
> - [Container Storage Interface (CSI) for Kubernetes GA (v1.13 — 15/01/2019)](https://kubernetes.io/blog/2019/01/15/container-storage-interface-ga/)
> - [GitHub: kubernetes-csi](https://github.com/kubernetes-csi)
> - [Kubernetes CSI Documentation](https://kubernetes-csi.github.io/docs/)
> - [Kubernetes Docs: Persistent Volumes & PVCs](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
> - [Medium: Kubernetes Storage: A Deep Dive (Hristo Stoychev)](https://medium.com/@h.stoychev87/kubernetes-storage-a-deep-dive-97c6600cb3e3)

*(Mở [index.html](./index.html) bằng trình duyệt để xem phiên bản tương tác gồm cả **Phần 1: Các thành phần** và **Phần 2: Sơ đồ luồng hoạt động động**.)*

---

## 1. Tại sao Kubernetes cần CSI? (In-Tree → Out-of-Tree)

Trước khi có CSI, các plugin lưu trữ (`in-tree`) được nhúng thẳng vào mã nguồn và binary lõi của Kubernetes (`kube-controller-manager`, `kubelet`). Điều này gây ra 3 hạn chế lớn:

1. Nhà cung cấp storage phải chờ chu kỳ phát hành của Kubernetes để thêm tính năng hoặc vá lỗi.
2. Lỗi hoặc lỗ hổng bảo mật trong plugin bên thứ ba ảnh hưởng trực tiếp tới thành phần lõi K8s.
3. Gánh nặng bảo trì lớn cho đội ngũ Kubernetes core.

**CSI** (Alpha ở `v1.9`, Beta ở `v1.10`, **GA ở `v1.13` ngày 15/01/2019**) chuẩn hóa giao tiếp giữa container orchestrator và storage plugin bằng **gRPC qua Unix Domain Socket**, tách driver thành các container triển khai độc lập (`out-of-tree`).

---

## 2. Mô hình triển khai chuẩn trên Kubernetes

Theo khuyến nghị của `kubernetes-csi`, mỗi CSI driver luôn được tách thành **2 thành phần triển khai**:

1. **Controller Plugin (`Deployment` / `StatefulSet`)**
   - Chạy ở bất kỳ node nào, không cần `privileged`.
   - Gồm container **CSI Driver (Identity + Controller Service)** cùng các **Controller Sidecar** (`external-provisioner`, `external-attacher`, `external-resizer`, `external-snapshotter`, `external-health-monitor`, `livenessprobe`).
   - Sidecar giao tiếp với driver nội bộ qua `emptyDir` Unix Domain Socket (`/csi/csi.sock`).
   - Khi chạy nhiều replica cho HA, bật **leader election** để chỉ 1 bản ghi active xử lý tại một thời điểm.

2. **Node Plugin (`DaemonSet` trên mọi Worker Node)**
   - Chạy với `privileged: true` để có quyền gọi `mkfs`, `mount`, `umount`, `resize2fs`/`xfs_growfs` trên host.
   - Gồm container **CSI Driver (Identity + Node Service)** cùng **`node-driver-registrar`** (và `livenessprobe`).
   - Chia sẻ socket và thư mục mount với `kubelet` trên host qua `hostPath` với `mountPropagation: Bidirectional`.

---

## 3. Các đối tượng API của Kubernetes & CSI

| Đối tượng (Kind) | API Group | Phạm vi | Ai tạo / cập nhật | Vai trò chính |
|---|---|---|---|---|
| `StorageClass` | `storage.k8s.io/v1` | Cluster | Cluster Admin | Khuôn mẫu cấp phát động (`provisioner`, `parameters`, `reclaimPolicy`, `allowVolumeExpansion`, `volumeBindingMode`). |
| `PersistentVolumeClaim` (`PVC`) | `core (v1)` | Namespaced | User / App | Yêu cầu dung lượng, `accessModes`, `volumeMode`, `storageClassName`. Pod chỉ mount PVC. |
| `PersistentVolume` (`PV`) | `core (v1)` | Cluster | Admin / `external-provisioner` | Đại diện 1 volume thực tế (`spec.csi.driver`, `volumeHandle`, `fsType`, `nodeAffinity`, `reclaimPolicy`). |
| `VolumeAttachment` | `storage.k8s.io/v1` | Cluster | AD Controller / `external-attacher` | Biểu thị yêu cầu gắn/tháo 1 PV vào 1 Node (`status.attached`). |
| `CSIDriver` | `storage.k8s.io/v1` | Cluster | Driver Installer | Khai báo hành vi driver cho K8s (`attachRequired`, `podInfoOnMount`, `fsGroupPolicy`, `volumeLifecycleModes`). |
| `CSINode` | `storage.k8s.io/v1` | Cluster | `kubelet` (auto) | Danh sách CSI driver đã đăng ký trên từng Node, kèm `nodeID`, `topologyKeys`, `allocatable.count`. |
| `CSIStorageCapacity` | `storage.k8s.io/v1` | Namespaced | `external-provisioner` | Báo cáo dung lượng khả dụng theo topology để `kube-scheduler` lập lịch có nhận thức dung lượng. |
| `VolumeSnapshot` | `snapshot.storage.k8s.io/v1` | Namespaced | User / App | Yêu cầu chụp snapshot point-in-time từ một PVC. |
| `VolumeSnapshotContent` | `snapshot.storage.k8s.io/v1` | Cluster | `snapshot-controller` | Đại diện bản snapshot thực tế trên backend (`snapshotHandle`, `restoreSize`, `readyToUse`). |
| `VolumeSnapshotClass` | `snapshot.storage.k8s.io/v1` | Cluster | Cluster Admin | Cấu hình driver snapshot và `deletionPolicy` (`Delete` / `Retain`). |

---

## 4. Kiến thức cốt lõi PV, PVC & Abstraction Stack

```text
[ Pod / Container ] ──(mount)──► [ PVC (Developer) ] ──(bind 1-1)──► [ PV (Cluster) ]
                                                                          │
                                                    [ Storage Backend ] ◄─┴─ [ StorageClass → CSI Driver ]
```

### Vòng đời (Lifecycle)
1. **Provisioning:** *Static* (Admin tạo PV thủ công) hoặc *Dynamic* (tự tạo PV từ `StorageClass` qua `external-provisioner`).
2. **Binding:** Vòng lặp của `PV Controller` ghép nối **1-1** giữa `PVC` và `PV` khớp nhau, gắn tham chiếu hai chiều.
3. **Using:** Pod mount `PVC`. Finalizer `kubernetes.io/pvc-protection` bảo vệ không cho xóa PVC khi Pod còn chạy.
4. **Reclaiming:** Khi xóa PVC, cluster thu hồi PV/dữ liệu theo `persistentVolumeReclaimPolicy`.

### Phases
- **PV (`status.phase`):** `Available` → `Bound` → `Released` → `Failed`
- **PVC (`status.phase`):** `Pending` → `Bound` → `Lost`

### Access Modes
- **`ReadWriteOnce` (RWO):** Đọc/ghi trên **1 Node** (nhiều Pod cùng node vẫn dùng chung được).
- **`ReadOnlyMany` (ROX):** Chỉ đọc đồng thời trên **nhiều Node**.
- **`ReadWriteMany` (RWX):** Đọc/ghi đồng thời trên **nhiều Node** (NFS, EFS, CephFS...).
- **`ReadWriteOncePod` (RWOP):** Đọc/ghi bởi duy nhất **1 Pod** trong toàn cluster (chỉ hỗ trợ CSI).

### Reclaim Policies & Volume Binding Modes
- **Reclaim Policy:** `Delete` (xóa cả PV & disk thật) | `Retain` (giữ PV ở `Released` & giữ dữ liệu) | `Recycle` (*deprecated*).
- **Volume Binding Mode:** `Immediate` (provision ngay khi tạo PVC) | `WaitForFirstConsumer` (chờ Pod được schedule xong mới chọn zone & provision — khuyến nghị cho multi-AZ).
- **Volume Mode:** `Filesystem` (mặc định, mount thư mục) | `Block` (thiết bị block thô qua `volumeDevices`).

---

## 5. Các thành phần lõi Kubernetes & CSI Sidecars

### Thành phần lõi K8s
- **`kube-apiserver`:** Nguồn chân lý trung tâm lưu trữ mọi object trong etcd.
- **`kube-scheduler`:** Chọn node phù hợp dựa trên `nodeAffinity`, `CSINode` và `CSIStorageCapacity`.
- **`PV Controller`** (`kube-controller-manager`): Gắn annotation provisioner, bind `PVC ↔ PV`, xử lý Reclaim Policy.
- **`Attach/Detach Controller`** (`kube-controller-manager`): Tạo/xóa `VolumeAttachment` khi `CSIDriver.attachRequired = true`.
- **`snapshot-controller`** (cài riêng, từ repo `external-snapshotter`): Quản lý `VolumeSnapshot ↔ VolumeSnapshotContent`.
- **`kubelet` (Volume Manager & Plugin Watcher):** Xử lý đăng ký plugin, cập nhật `CSINode`, gọi `NodeStage`/`NodePublish`/`NodeExpand`/`Unpublish`/`Unstage`.

### CSI Sidecar Containers (`github.com/kubernetes-csi`)
| Sidecar | Vị trí | gRPC gọi xuống Driver | Vai trò |
|---|---|---|---|
| `external-provisioner` | Controller Pod | `CreateVolume`, `DeleteVolume`, `GetCapacity` | Cấp phát động / clone / restore volume, tạo PV và cập nhật `CSIStorageCapacity`. |
| `external-attacher` | Controller Pod | `ControllerPublishVolume`, `ControllerUnpublishVolume` | Watch `VolumeAttachment`, gắn/tháo đĩa khỏi node và cập nhật `status.attached`. |
| `external-resizer` | Controller Pod | `ControllerExpandVolume` | Watch PVC tăng dung lượng, mở rộng backend disk và đặt `FileSystemResizePending`. |
| `external-snapshotter` | Controller Pod | `CreateSnapshot`, `DeleteSnapshot`, `ListSnapshots` | Watch `VolumeSnapshotContent`, chụp/xóa snapshot và cập nhật `readyToUse`. |
| `external-health-monitor` | Controller / Agent | `ControllerGetVolume`, `ListVolumes` | Giám sát tình trạng bất thường của volume và phản ánh lên Event/condition của PVC. |
| `node-driver-registrar` | Node DaemonSet | `NodeGetInfo`, `GetPluginInfo` | Đăng ký CSI Node Driver với `kubelet` qua `plugins_registry`. |
| `livenessprobe` | Cả Controller & Node | `Identity/Probe()` | Kiểm tra driver còn sống và mở HTTP `/healthz` cho `kubelet` tự restart khi treo. |

---

## 6. 3 gRPC Services của chuẩn CSI Spec

1. **`Identity` Service** *(bắt buộc ở cả Controller & Node)*:
   - `GetPluginInfo()`, `GetPluginCapabilities()`, `Probe()`
2. **`Controller` Service** *(Controller Pod)*:
   - `CreateVolume`, `DeleteVolume`, `ControllerPublishVolume`, `ControllerUnpublishVolume`, `ValidateVolumeCapabilities`, `ListVolumes`, `GetCapacity`, `ControllerGetCapabilities`, `CreateSnapshot`, `DeleteSnapshot`, `ListSnapshots`, `ControllerExpandVolume`, `ControllerGetVolume`
3. **`Node` Service** *(Node DaemonSet)*:
   - `NodeGetInfo`, `NodeGetCapabilities`, `NodeStageVolume`, `NodeUnstageVolume`, `NodePublishVolume`, `NodeUnpublishVolume`, `NodeExpandVolume`, `NodeGetVolumeStats`

---

## 7. Đường dẫn Socket & thư mục quan trọng trên Host

| Đường dẫn | Loại / Vị trí | Mục đích |
|---|---|---|
| `/csi/csi.sock` | `emptyDir` (Controller Pod) | Socket gRPC nội bộ giữa sidecars và CSI Controller Driver. |
| `/var/lib/kubelet/plugins/<driver>/csi.sock` | `hostPath` (Worker Node) | Socket để `kubelet` gọi các hàm gRPC Node Service. |
| `/var/lib/kubelet/plugins_registry/<driver>-reg.sock` | `hostPath` (Worker Node) | Socket để `node-driver-registrar` đăng ký với `kubelet`. |
| `/var/lib/kubelet/plugins/kubernetes.io/csi/<driver>/<hash>/globalmount` | `Bidirectional` | `staging_target_path` — điểm mount toàn cục (`NodeStageVolume`). |
| `/var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~csi/<pv>/mount` | `Bidirectional` | `target_path` — điểm bind-mount riêng của từng Pod (`NodePublishVolume`). |

---

## 8. StatefulSets, Bảo mật & Quota trên Production

*(Tổng hợp thực tiễn vận hành từ bài "Kubernetes Storage: A Deep Dive")*

### StatefulSet & `volumeClaimTemplates`
- Mỗi replica của StatefulSet tự động nhận **1 PVC riêng** gắn với định danh cố định (vd: `data-db-0`, `data-db-1`). Khi Pod bị reschedule sang node khác, nó luôn gắn lại đúng PV ban đầu.
- Kiểm soát vòng đời PVC mồ côi tự động bằng `persistentVolumeClaimRetentionPolicy`:
  ```yaml
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Delete   # hoặc Retain (mặc định, giữ an toàn dữ liệu)
    whenScaled: Retain    # tránh mất data khi tạm scale xuống
  ```

### SecurityContext (`fsGroup`), Encryption & ResourceQuota
- **`fsGroup` & `fsGroupChangePolicy`:** Container non-root cần `fsGroup` để đọc/ghi volume. Với volume chứa rất nhiều file, đặt `fsGroupChangePolicy: OnRootMismatch` để tránh Pod startup chậm do `chown` đệ quy.
- **Reclaim Policy & Mã hóa:** Database production nên đặt `reclaimPolicy: Retain` và bật encryption at rest trên `StorageClass.parameters` (kèm KMS key / Secret).
- **Storage `ResourceQuota`:** Kiểm soát dung lượng và số lượng PVC theo namespace (hoặc theo từng StorageClass):
  ```yaml
  hard:
    requests.storage: 500Gi
    persistentvolumeclaims: "20"
    fast-nvme.storageclass.storage.k8s.io/requests.storage: 100Gi
  ```

---

## 9. Cẩm nang Troubleshooting các lỗi CSI / PVC thường gặp

| Triệu chứng / Lỗi | Giai đoạn nghẽn | Nguyên nhân phổ biến | Lệnh kiểm tra nhanh |
|---|---|---|---|
| **PVC kẹt `Pending`** | Provision / Bind | Sai `storageClassName`, hết `ResourceQuota`, chưa có Pod (`WaitForFirstConsumer`), hoặc lỗi quyền/API backend. | `kubectl describe pvc <name>` |
| **`Multi-Attach error` (RWO)** | `ControllerPublish` | Volume `ReadWriteOnce` vẫn gắn trên node cũ khi RollingUpdate tạo Pod mới ở node khác. | `kubectl get volumeattachment -o wide` |
| **`FailedMount` / Permission Denied** | `NodeStage` / `Publish` | Thiếu `MountPropagation: Bidirectional` trên DaemonSet, lỗi `csi.sock`, hoặc thiếu `fsGroup`. | `kubectl describe pod <pod> && kubectl logs ds/<csi-node>` |
| **`FileSystemResizePending` kẹt** | `NodeExpandVolume` | Backend đã mở rộng nhưng chưa có Pod mount để kubelet chạy `resize2fs`/`xfs_growfs`. | `kubectl get pvc <name> -o yaml` |
| **PVC kẹt `Terminating`** | Cleanup / Finalizer | Finalizer `kubernetes.io/pvc-protection` chặn vì còn Pod tham chiếu PVC. | `kubectl describe pvc <name> \| grep "Used By"` |

---

*Bước tiếp theo: Mở [index.html](./index.html) → chuyển sang **Phần 2 · Các luồng hoạt động (Hình động)** để xem gói tin REST / gRPC / Host OS / Storage I/O chạy trực tiếp qua từng thành phần.*
