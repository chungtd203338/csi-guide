# Phần 1: Các thành phần của Kubernetes CSI

> Tài liệu tham khảo:
> - [Container Storage Interface (CSI) for Kubernetes GA (v1.13)](https://kubernetes.io/blog/2019/01/15/container-storage-interface-ga/)
> - [GitHub: kubernetes-csi](https://github.com/kubernetes-csi)
> - [Kubernetes CSI Documentation](https://kubernetes-csi.github.io/docs/)
> - [Kubernetes Docs: Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
> - [Kubernetes Storage: A Deep Dive (Hristo Stoychev)](https://medium.com/@h.stoychev87/kubernetes-storage-a-deep-dive-97c6600cb3e3)

*(Phiên bản tương tác gồm Phần 1 và sơ đồ luồng động Phần 2: [index.html](./index.html).)*

---

## 1. Bối cảnh: In-Tree đến Out-of-Tree (CSI)

Trước CSI, các volume plugin (`in-tree`) được biên dịch trực tiếp vào binary lõi của Kubernetes (`kube-controller-manager`, `kubelet`), dẫn đến:

1. Chu kỳ cập nhật và vá lỗi phụ thuộc vào lịch phát hành của Kubernetes.
2. Lỗi hoặc lỗ hổng bảo mật trong plugin bên thứ ba tác động trực tiếp đến tiến trình lõi.
3. Chi phí bảo trì cao cho đội ngũ Kubernetes core.

**Container Storage Interface (CSI)** (Alpha `v1.9`, Beta `v1.10`, GA `v1.13` ngày 15/01/2019) chuẩn hóa giao diện giữa orchestrator và storage driver qua **gRPC trên Unix Domain Socket**, cho phép đóng gói, triển khai và nâng cấp driver độc lập (`out-of-tree`).

---

## 2. Mô hình triển khai chuẩn trên Kubernetes

Theo kiến trúc khuyến nghị của `kubernetes-csi`, một CSI driver được tách thành 2 thành phần:

1. **Controller Plugin (`Deployment` / `StatefulSet`)**
   - Không yêu cầu quyền `privileged`; có thể chạy trên bất kỳ node nào.
   - Chứa container **CSI Driver (Identity + Controller Service)** cùng các controller sidecar (`external-provisioner`, `external-attacher`, `external-resizer`, `external-snapshotter`, `external-health-monitor`, `livenessprobe`).
   - Chia sẻ Unix Domain Socket nội bộ qua volume `emptyDir` (`/csi/csi.sock`).
   - Khi triển khai nhiều replica để đảm bảo tính sẵn sàng cao (HA), sử dụng **leader election** để chỉ một instance active xử lý tại một thời điểm.

2. **Node Plugin (`DaemonSet` trên mọi Worker Node)**
   - Yêu cầu `privileged: true` để thực hiện `mkfs`, `mount`, `umount`, `resize2fs`/`xfs_growfs` trên host.
   - Chứa container **CSI Driver (Identity + Node Service)**, **`node-driver-registrar`** và **`livenessprobe`**.
   - Chia sẻ socket và thư mục mount với `kubelet` qua `hostPath` với `mountPropagation: Bidirectional`.

---

## 3. Các đối tượng API của Kubernetes và CSI

| Đối tượng (Kind) | API Group | Phạm vi | Thành phần quản lý | Chức năng |
|---|---|---|---|---|
| `StorageClass` | `storage.k8s.io/v1` | Cluster | Cluster Admin | Cấu hình cấp phát động (`provisioner`, `parameters`, `reclaimPolicy`, `allowVolumeExpansion`, `volumeBindingMode`). |
| `PersistentVolumeClaim` (`PVC`) | `core (v1)` | Namespaced | User / Workload | Khai báo yêu cầu lưu trữ (dung lượng, `accessModes`, `volumeMode`, `storageClassName`). |
| `PersistentVolume` (`PV`) | `core (v1)` | Cluster | Admin / `external-provisioner` | Tài nguyên đại diện volume thực tế (`spec.csi.driver`, `volumeHandle`, `fsType`, `nodeAffinity`, `claimRef`). |
| `VolumeAttachment` | `storage.k8s.io/v1` | Cluster | AD Controller / `external-attacher` | Biểu thị trạng thái attach/detach giữa 1 PV và 1 Node (`status.attached`, `status.attachmentMetadata`). |
| `CSIDriver` | `storage.k8s.io/v1` | Cluster | Driver Installer | Khai báo hành vi driver cho K8s (`attachRequired`, `podInfoOnMount`, `fsGroupPolicy`, `volumeLifecycleModes`). |
| `CSINode` | `storage.k8s.io/v1` | Cluster | `kubelet` | Danh sách CSI driver đã đăng ký trên từng Node (`nodeID`, `topologyKeys`, `allocatable.count`). |
| `CSIStorageCapacity` | `storage.k8s.io/v1` | Namespaced | `external-provisioner` | Dung lượng khả dụng theo topology phục vụ lập lịch của `kube-scheduler`. |
| `VolumeSnapshot` | `snapshot.storage.k8s.io/v1` | Namespaced | User / Workload | Yêu cầu tạo snapshot point-in-time từ PVC. |
| `VolumeSnapshotContent` | `snapshot.storage.k8s.io/v1` | Cluster | `snapshot-controller` / `external-snapshotter` | Đại diện bản snapshot trên backend (`snapshotHandle`, `restoreSize`, `readyToUse`). |
| `VolumeSnapshotClass` | `snapshot.storage.k8s.io/v1` | Cluster | Cluster Admin | Cấu hình driver snapshot và `deletionPolicy` (`Delete` / `Retain`). |

---

## 4. Abstraction Stack, PV và PVC

```text
[ Pod / Container ] ──(mount)──► [ PVC (Namespaced) ] ──(bind 1-1)──► [ PV (Cluster) ]
                                                                            │
                                                      [ Storage Backend ] ◄─┴─ [ StorageClass -> CSI Driver ]
```

### Vòng đời (Lifecycle)
1. **Provisioning:** *Static* (tạo PV trước) hoặc *Dynamic* (`external-provisioner` theo dõi annotation `volume.kubernetes.io/storage-provisioner`, fallback `volume.beta.kubernetes.io/storage-provisioner`, gọi `CreateVolume`, tạo PV có sẵn `spec.claimRef` và annotation `pv.kubernetes.io/provisioned-by`).
2. **Binding:** `PV Controller` xác thực tương thích 1-1 giữa `PVC` và `PV`, cập nhật `status.phase = Bound`.
3. **Using:** Pod mount `PVC`. Finalizer `kubernetes.io/pvc-protection` chặn xóa PVC khi còn Pod tham chiếu; `kubernetes.io/pv-protection` chặn xóa PV khi còn `Bound`.
4. **Reclaiming:** Khi PVC bị xóa, `PV Controller` chuyển PV sang `Released` và xử lý theo `persistentVolumeReclaimPolicy`.

### Phases
- **PV (`status.phase`):** `Available` | `Bound` | `Released` | `Failed`
- **PVC (`status.phase`):** `Pending` | `Bound` | `Lost`

### Access Modes, Reclaim Policies và Volume Modes
- **Access Modes:** `ReadWriteOnce` (`RWO`, 1 node đọc/ghi) | `ReadOnlyMany` (`ROX`, nhiều node chỉ đọc) | `ReadWriteMany` (`RWX`, nhiều node đọc/ghi) | `ReadWriteOncePod` (`RWOP`, 1 Pod đọc/ghi — chỉ hỗ trợ CSI).
- **Reclaim Policy:** `Delete` (xóa PV và volume backend) | `Retain` (giữ PV ở `Released` và giữ dữ liệu) | `Recycle` (*deprecated*).
- **Volume Binding Mode:** `Immediate` (provision ngay khi tạo PVC) | `WaitForFirstConsumer` (chờ `kube-scheduler` gắn annotation `volume.kubernetes.io/selected-node` rồi mới provision).
- **Volume Mode:** `Filesystem` (mặc định, mount vào thư mục) | `Block` (thiết bị block thô qua `volumeDevices`).

---

## 5. Thành phần lõi Kubernetes và CSI Sidecars

### Thành phần lõi K8s
- **`kube-apiserver`:** Nguồn dữ liệu trung tâm (etcd) cung cấp REST/Watch API.
- **`kube-scheduler`:** Lập lịch Pod dựa trên `nodeAffinity`, `CSINode.allocatable` và `CSIStorageCapacity`.
- **`PV Controller`** (`kube-controller-manager`): Gắn annotation provisioner, xác thực bind `PVC <-> PV`, xử lý pha `Released` và reclaim policy.
- **`Attach/Detach Controller`** (`kube-controller-manager`): Tạo/xóa `VolumeAttachment` khi `CSIDriver.attachRequired = true`.
- **`snapshot-controller`** (triển khai độc lập, mã nguồn trong `kubernetes-csi/external-snapshotter`): Quản lý vòng đời `VolumeSnapshot` và `VolumeSnapshotContent`.
- **`kubelet` (Volume Manager & Plugin Watcher):** Theo dõi thư mục `plugins_registry/`, gọi `GetInfo()` và `NotifyRegistrationStatus()` qua `reg.sock`, cập nhật `CSINode`, gọi các RPC Node Service (`NodeStageVolume` khi driver hỗ trợ capability `STAGE_UNSTAGE_VOLUME`, `NodePublishVolume`, `NodeExpandVolume`, `NodeUnpublishVolume`, `NodeUnstageVolume`).

### CSI Sidecar Containers (`github.com/kubernetes-csi`)
| Sidecar | Vị trí | gRPC liên quan | Chức năng |
|---|---|---|---|
| `external-provisioner` | Controller Pod | `CreateVolume`, `DeleteVolume`, `GetCapacity` | Watch PVC/PV `Released`, tạo/xóa volume, tạo PV và cập nhật `CSIStorageCapacity`. |
| `external-attacher` | Controller Pod | `ControllerPublishVolume`, `ControllerUnpublishVolume` | Watch `VolumeAttachment`, gắn/tháo đĩa, ghi `attachmentMetadata`, quản lý finalizer `external-attacher/<driver>`. |
| `external-resizer` | Controller Pod | `ControllerExpandVolume` | Watch PVC tăng dung lượng, mở rộng backend disk, cập nhật `allocatedResources`, `allocatedResourceStatuses` và `FileSystemResizePending`. |
| `external-snapshotter` | Controller Pod | `CreateSnapshot`, `DeleteSnapshot`, `ListSnapshots` | Watch `VolumeSnapshotContent`, quản lý snapshot handle, `readyToUse` và các finalizer bảo vệ snapshot. |
| `external-health-monitor` | Controller / Agent | `ControllerGetVolume`, `ListVolumes` | Giám sát tình trạng bất thường của volume và phản ánh qua Event/condition của PVC. |
| `node-driver-registrar` | Node DaemonSet | `NodeGetInfo`, `GetPluginInfo` | Truy vấn tên driver qua `csi.sock` và mở registration socket trong `plugins_registry/` cho `kubelet` Plugin Watcher. |
| `livenessprobe` | Controller & Node | `Identity/Probe()` | Gọi `Probe()` định kỳ và mở HTTP `/healthz` cho `kubelet` liveness probe. |

### Ghi chú kỹ thuật từ mã nguồn `kubernetes-csi`
- **`external-attacher` (`pkg/controller/util.go`):** Gỡ finalizer trên `VolumeAttachment` **trước** khi xóa trạng thái `attached=true` để tránh gọi lặp `ControllerUnpublishVolume` nếu xảy ra timeout.
- **`external-snapshotter` (`pkg/utils/util.go`):** Các finalizer chuẩn gồm `snapshot.storage.kubernetes.io/volumesnapshotcontent-bound-protection`, `volumesnapshot-bound-protection`, `volumesnapshot-as-source-protection`, và `pvc-as-source-protection`.
- **`external-resizer` (`pkg/controller/controller.go`):** Theo dõi trạng thái mở rộng qua `PVC.status.allocatedResourceStatuses["storage"]` (`ControllerResizeInProgress`, `NodeResizePending`, `NodeResizeInProgress`) kết hợp condition `FileSystemResizePending`.

---

## 6. Ba gRPC Services của chuẩn CSI Spec

1. **`Identity` Service** *(Controller & Node)*: `GetPluginInfo()`, `GetPluginCapabilities()`, `Probe()`
2. **`Controller` Service** *(Controller Pod)*: `CreateVolume`, `DeleteVolume`, `ControllerPublishVolume`, `ControllerUnpublishVolume`, `ValidateVolumeCapabilities`, `ListVolumes`, `GetCapacity`, `ControllerGetCapabilities`, `CreateSnapshot`, `DeleteSnapshot`, `ListSnapshots`, `ControllerExpandVolume`, `ControllerGetVolume`
3. **`Node` Service** *(Node DaemonSet)*: `NodeGetInfo`, `NodeGetCapabilities`, `NodeStageVolume`, `NodeUnstageVolume`, `NodePublishVolume`, `NodeUnpublishVolume`, `NodeExpandVolume`, `NodeGetVolumeStats`

---

## 7. Đường dẫn Socket và thư mục trên Host

| Đường dẫn | Loại / Vị trí | Chức năng |
|---|---|---|
| `/csi/csi.sock` | `emptyDir` (Controller Pod) | Endpoint gRPC nội bộ giữa sidecars và CSI Controller Driver. |
| `/var/lib/kubelet/plugins/<driver>/csi.sock` | `hostPath` (Worker Node) | Endpoint gRPC mà `kubelet` gọi xuống CSI Node Driver. |
| `/var/lib/kubelet/plugins_registry/<driver>-reg.sock` | `hostPath` (Worker Node) | Socket do `node-driver-registrar` tạo để `kubelet` Plugin Watcher gọi `GetInfo()` và `NotifyRegistrationStatus()`. |
| `/var/lib/kubelet/plugins/kubernetes.io/csi/<driver>/<hash>/globalmount` | `Bidirectional` | `staging_target_path` — điểm mount toàn cục (`NodeStageVolume`). |
| `/var/lib/kubelet/pods/<pod-uid>/volumes/kubernetes.io~csi/<pv>/mount` | `Bidirectional` | `target_path` — điểm bind-mount riêng của từng Pod (`NodePublishVolume`). |

---

## 8. StatefulSets, Bảo mật và Quota

- **StatefulSet & `volumeClaimTemplates`:** Cấp phát PVC riêng cho từng replica gắn với định danh Pod (`data-db-0`, `data-db-1`). Kiểm soát PVC không còn sử dụng bằng `persistentVolumeClaimRetentionPolicy` (`whenDeleted`, `whenScaled`: `Retain` hoặc `Delete`).
- **`securityContext.fsGroup` & `fsGroupChangePolicy`:** Gán quyền sở hữu group cho container non-root; với volume có số lượng file lớn, đặt `fsGroupChangePolicy: OnRootMismatch` để giảm thời gian khởi động Pod.
- **Reclaim Policy & Encryption:** Workload dữ liệu quan trọng trên production nên cấu hình `reclaimPolicy: Retain` và bật mã hóa volume tại `StorageClass.parameters` kèm KMS key/Secret.
- **Storage `ResourceQuota`:** Giới hạn `requests.storage`, `persistentvolumeclaims` và quota theo từng StorageClass (`<storageclass>.storageclass.storage.k8s.io/requests.storage`).

---

## 9. Chẩn đoán lỗi (Troubleshooting)

| Triệu chứng | Giai đoạn | Nguyên nhân phổ biến | Lệnh kiểm tra |
|---|---|---|---|
| `PVC` kẹt `Pending` | Provision / Bind | Sai `storageClassName`, vượt `ResourceQuota`, chưa có Pod (`WaitForFirstConsumer`), lỗi API/quyền provisioner. | `kubectl describe pvc <name>` |
| `Multi-Attach error` (`RWO`) | `ControllerPublishVolume` | Volume `ReadWriteOnce` vẫn gắn trên node cũ trong quá trình reschedule / RollingUpdate. | `kubectl get volumeattachment -o wide` |
| `FailedMount` / Permission Denied | `NodeStage` / `NodePublish` | Thiếu `mountPropagation: Bidirectional`, lỗi `csi.sock`, hoặc thiếu `fsGroup`. | `kubectl describe pod <pod> && kubectl logs ds/<csi-node>` |
| `FileSystemResizePending` kẹt | `NodeExpandVolume` | Backend đã mở rộng nhưng chưa có Pod mount để `kubelet` chạy `resize2fs`/`xfs_growfs` (hoặc yêu cầu offline resize). | `kubectl get pvc <name> -o yaml` |
| `PVC` kẹt `Terminating` | Cleanup / Finalizer | Finalizer `kubernetes.io/pvc-protection` giữ vì còn Pod tham chiếu PVC. | `kubectl describe pvc <name> \| grep "Used By"` |
