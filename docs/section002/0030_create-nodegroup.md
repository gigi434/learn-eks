# EKSノードグループ作成コマンド

## コマンド

```bash
eksctl create nodegroup --cluster=eksdemo1 \
                       --region=us-east-1 \
                       --name=eksdemo1-ng-public1 \
                       --node-type=t3.medium \
                       --nodes=2 \
                       --nodes-min=2 \
                       --nodes-max=4 \
                       --node-volume-size=20 \
                       --ssh-access \
                       --ssh-public-key=kube-demo \
                       --managed \
                       --asg-access \
                       --external-dns-access \
                       --full-ecr-access \
                       --appmesh-access \
                       --alb-ingress-access
```

## 基本オプション

### `eksctl create nodegroup`
- 既存のEKSクラスターにノードグループを追加するコマンド

### `--cluster=eksdemo1`
- ノードグループを追加する対象のクラスター名

### `--region=us-east-1`
- クラスターが存在するAWSリージョン

### `--name=eksdemo1-ng-public1`
- ノードグループの名前
- クラスター内で一意である必要がある

## ノード設定オプション

### `--node-type=t3.medium`
- EC2インスタンスタイプの指定
- t3.medium: 2 vCPU、4 GiBメモリ

### `--nodes=2`
- 初期ノード数（Auto Scaling Groupの希望容量）

### `--nodes-min=2`
- 最小ノード数（Auto Scaling Groupの最小サイズ）

### `--nodes-max=4`
- 最大ノード数（Auto Scaling Groupの最大サイズ）

### `--node-volume-size=20`
- 各ノードのルートボリュームサイズ（GB）
- デフォルトは80GB

## アクセス設定オプション

### `--ssh-access`
- ノードへのSSHアクセスを有効化

### `--ssh-public-key=kube-demo`
- 使用するSSH公開鍵の名前
- 事前にAWS EC2でキーペアを作成しておく必要がある

### `--managed`
- EKSマネージドノードグループとして作成
- AWSがノードの更新やパッチ適用を管理

## IAMポリシー関連オプション

各オプションは特定のAWSサービスへのアクセス権限をノードに付与します：

### `--asg-access`
- Auto Scaling Group操作権限
- Cluster Autoscalerの使用に必要
- 以下のような権限を付与：
  - `autoscaling:DescribeAutoScalingGroups`
  - `autoscaling:DescribeAutoScalingInstances`
  - `autoscaling:SetDesiredCapacity`
  - `autoscaling:TerminateInstanceInAutoScalingGroup`

### `--external-dns-access`
- Route 53操作権限
- External DNSコントローラーの使用に必要
- 以下のような権限を付与：
  - `route53:ChangeResourceRecordSets`
  - `route53:ListHostedZones`
  - `route53:ListResourceRecordSets`

### `--full-ecr-access`
- Elastic Container Registry (ECR) へのフルアクセス
- コンテナイメージのpull/pushが可能
- プライベートレジストリの使用に必要

### `--appmesh-access`
- AWS App Meshへのアクセス権限
- サービスメッシュ機能の使用に必要

### `--alb-ingress-access`
- Application Load Balancer (ALB) の操作権限
- AWS Load Balancer Controllerの使用に必要
- 以下のような権限を付与：
  - `elasticloadbalancing:*`
  - `ec2:CreateSecurityGroup`
  - `ec2:Describe*`
  - `iam:CreateServiceLinkedRole`

## 使用例

このコマンドは、本番環境に近い設定でノードグループを作成する場合の典型的な例です：

1. **可用性**: 最小2ノードで高可用性を確保
2. **スケーラビリティ**: 最大4ノードまで自動スケール可能
3. **管理性**: SSHアクセスとマネージドノードグループで運用が容易
4. **統合性**: 各種AWSサービスとの連携に必要な権限を事前に付与

## 注意事項

- SSH公開鍵（kube-demo）は事前にAWS EC2で作成しておく必要があります
- 各IAMポリシーオプションは、対応するKubernetesコントローラーやアプリケーションを使用する場合にのみ必要です
- ノードグループ作成後、`kubectl get nodes`でノードが正常に追加されたことを確認してください