# EFS CSI Driver

## 概要

EFS CSI (Container Storage Interface) DriverはAmazon EFS（Elastic File System）をKubernetesクラスタで使用するためのドライバーです。

## Amazon EFSとは

- AWSが提供するフルマネージドなNFSファイルシステム
- 複数のEC2インスタンスから同時にアクセス可能
- 自動的にスケールし、ペタバイト規模まで拡張可能
- 高可用性と高耐久性（99.999999999%）

## EFS CSI Driverの特徴

### 主な機能
- **動的プロビジョニング**: アクセスポイントを使用した動的プロビジョニング
- **複数Pod同時アクセス**: ReadWriteManyモードをサポート
- **暗号化**: 保存時および転送時の暗号化をサポート
- **パフォーマンスモード**: 汎用モードと最大I/Oモードを選択可能

### ストレージクラス
- **標準**: 頻繁にアクセスされるデータ用
- **低頻度アクセス (IA)**: アクセス頻度の低いデータ用（コスト最適化）

## インストール方法

```bash
# EKSアドオンとしてインストール
aws eks create-addon \
  --cluster-name my-cluster \
  --addon-name aws-efs-csi-driver \
  --service-account-role-arn arn:aws:iam::111122223333:role/AmazonEKS_EFS_CSI_DriverRole
```

## 使用例

### EFSファイルシステムの作成

```bash
# EFSファイルシステムを作成
aws efs create-file-system \
  --performance-mode generalPurpose \
  --throughput-mode bursting \
  --encrypted \
  --tags "Key=Name,Value=my-efs"
```

### StorageClassの定義

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-xxxxxxxxx
  directoryPerms: "700"
  gidRangeStart: "1000"
  gidRangeEnd: "2000"
  basePath: "/dynamic_provisioning"
```

### PersistentVolumeClaimの作成

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-claim
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs-sc
  resources:
    requests:
      storage: 5Gi
```

### 複数Podでの共有使用

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: efs-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: efs-app
  template:
    metadata:
      labels:
        app: efs-app
    spec:
      containers:
      - name: app
        image: nginx
        volumeMounts:
        - name: shared-storage
          mountPath: /shared
      volumes:
      - name: shared-storage
        persistentVolumeClaim:
          claimName: efs-claim
```

## EBSとの比較

| 特徴 | EFS | EBS |
|------|-----|-----|
| アクセスモード | ReadWriteMany | ReadWriteOnce |
| 可用性 | マルチAZ | シングルAZ |
| スケーラビリティ | 自動スケール | 手動サイズ変更 |
| パフォーマンス | レイテンシが高い | 低レイテンシ |
| 料金体系 | 使用量ベース | プロビジョニングサイズベース |

## ベストプラクティス

1. **パフォーマンスモードの選択**: 
   - 低レイテンシが必要な場合は汎用モード
   - 高スループットが必要な場合は最大I/Oモード

2. **ライフサイクル管理**: 
   - 頻繁にアクセスしないファイルはIAストレージクラスに移行

3. **セキュリティ**: 
   - 暗号化を有効化
   - セキュリティグループで適切なアクセス制御

4. **監視**: 
   - CloudWatchでパフォーマンスメトリクスを監視