# EKSノードグループ作成コマンドの詳細解説

## 完全なコマンド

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

## 各オプションの詳細説明

### 基本設定

#### `eksctl create nodegroup`
- EKSクラスターにワーカーノードのグループを追加するコマンド

#### `--cluster=eksdemo1`
- 接続先のEKSクラスター名
- 事前に作成されている必要がある

#### `--region=us-east-1`
- AWSリージョンの指定
- クラスターと同じリージョンにする必要がある

#### `--name=eksdemo1-ng-public1`
- ノードグループの名前
- クラスター内で一意である必要がある
- 命名規則：`{クラスター名}-ng-{用途}`

### ノード構成

#### `--node-type=t3.medium`
- EC2インスタンスタイプ
- t3.medium: 2 vCPU、4GB メモリ
- アプリケーションの要件に応じて選択

#### `--nodes=2`
- 初期ノード数
- 起動時に作成されるノードの数

#### `--nodes-min=2`
- 最小ノード数
- オートスケーリングで縮小される際の下限

#### `--nodes-max=4`
- 最大ノード数
- オートスケーリングで拡張される際の上限

#### `--node-volume-size=20`
- 各ノードのルートボリュームサイズ（GB）
- コンテナイメージやログの保存に使用

### アクセス設定

#### `--ssh-access`
- ノードへのSSHアクセスを有効化
- トラブルシューティング用

#### `--ssh-public-key=kube-demo`
- 使用するEC2キーペア名
- 事前にAWSで作成しておく必要がある

### 管理設定

#### `--managed`
- EKSマネージドノードグループとして作成
- AWSがノードの更新・パッチ適用を自動管理
- セルフマネージドより運用が簡単

### IAM権限設定

#### `--asg-access`
- Auto Scaling Group へのアクセス権限
- クラスターオートスケーラーの使用に必要

#### `--external-dns-access`
- Route 53へのアクセス権限
- External DNSアドオンでDNSレコードの自動管理が可能

#### `--full-ecr-access`
- Elastic Container Registry への完全アクセス権限
- プライベートコンテナイメージの取得に必要

#### `--appmesh-access`
- AWS App Meshへのアクセス権限
- サービスメッシュ機能の利用に必要

#### `--alb-ingress-access`
- Application Load Balancer へのアクセス権限
- AWS Load Balancer Controllerの使用に必要

## このコマンドで作成されるもの

1. **EC2インスタンス**
   - t3.medium × 2台（初期）
   - 20GBのストレージ付き

2. **Auto Scaling Group**
   - 2〜4台の範囲で自動スケーリング

3. **IAMロール**
   - 指定された権限を持つノード用IAMロール

4. **セキュリティグループ**
   - クラスターとの通信用
   - SSHアクセス用（有効化時）

## 使用例とベストプラクティス

### 開発環境向け
```bash
# 最小構成、SSHアクセスあり
--node-type=t3.small --nodes=1 --nodes-min=1 --nodes-max=3 --ssh-access
```

### 本番環境向け
```bash
# 高可用性構成、SSHアクセスなし
--node-type=t3.large --nodes=3 --nodes-min=3 --nodes-max=10
```

### コスト最適化
```bash
# スポットインスタンスの使用
--spot --instance-types=t3.medium,t3a.medium
```

## 注意事項

1. **コスト**: ノード数とインスタンスタイプに応じて課金される
2. **リージョン**: クラスターと同じリージョンに作成する
3. **IAM権限**: 必要な権限のみ付与（最小権限の原則）
4. **スケーリング**: アプリケーションの負荷に応じて適切に設定