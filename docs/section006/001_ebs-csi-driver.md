# EBS CSI Driver

## 概要

EBS CSI (Container Storage Interface) DriverはAmazon EBS（Elastic Block Store）ボリュームをKubernetesクラスタで使用するためのドライバーです。

## Amazon EBSとは

- AWSが提供するブロックストレージサービス
- EC2インスタンスにアタッチして使用
- 高可用性と耐久性を提供
- スナップショット機能でバックアップ可能

## EBS CSI Driverの特徴

### 主な機能
- **動的プロビジョニング**: PersistentVolumeClaimに基づいて自動的にEBSボリュームを作成
- **ボリュームスナップショット**: Kubernetesネイティブなスナップショット機能をサポート
- **ボリュームリサイズ**: 稼働中のボリュームサイズ変更が可能
- **暗号化**: EBSボリュームの暗号化をサポート

### サポートするボリュームタイプ
- gp3 (General Purpose SSD)
- gp2 (General Purpose SSD)
- io2 (Provisioned IOPS SSD)
- io1 (Provisioned IOPS SSD)
- st1 (Throughput Optimized HDD)
- sc1 (Cold HDD)

## インストール方法

```bash
# EKSアドオンとしてインストール
aws eks create-addon \
  --cluster-name my-cluster \
  --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::111122223333:role/AmazonEKS_EBS_CSI_DriverRole
```

## 使用例

### StorageClassの定義

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-sc
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
volumeBindingMode: WaitForFirstConsumer
```

### PersistentVolumeClaimの作成

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-claim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-sc
  resources:
    requests:
      storage: 10Gi
```

### Podでの使用

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: persistent-storage
      mountPath: /data
  volumes:
  - name: persistent-storage
    persistentVolumeClaim:
      claimName: ebs-claim
```

## 制限事項

- EBSボリュームは単一のAZに固定される
- 複数のノードから同時にマウントできない（ReadWriteOnceのみ）
- ボリュームは同じAZ内のノードにのみアタッチ可能

## ベストプラクティス

1. **適切なボリュームタイプの選択**: ワークロードに応じて最適なEBSタイプを選択
2. **スナップショットの定期作成**: データ保護のため定期的にスナップショットを作成
3. **暗号化の有効化**: セキュリティのためボリューム暗号化を有効にする
4. **タグ付け**: コスト管理のため適切なタグを設定