# EKSノードグループのSSH公開鍵について

## SSH公開鍵が必要な理由

ノードグループ作成時に`--ssh-access`と`--ssh-public-key=kube-demo`オプションを指定する場合、事前にAWS EC2でキーペアを作成しておく必要があります。

### 主な用途

1. **ノードへの直接アクセス**
   - EC2インスタンス（ワーカーノード）へSSH接続が可能になります
   - 管理者がノードに直接ログインできます

2. **トラブルシューティング**
   - ノードに問題が発生した場合の調査
   - ログファイルの確認
   - システム設定の確認・修正

3. **セキュリティ**
   - 事前に作成したキーペアによる認証
   - 認証された管理者のみがアクセス可能

## SSH公開鍵なしでの運用

SSH公開鍵は必須ではありません。以下のようにオプションを削除すれば、SSHアクセスなしでノードグループを作成できます：

```bash
eksctl create nodegroup \
  --cluster=eksdemo1 \
  --region=us-east-1 \
  --name=eksdemo1-ng-public1 \
  --node-type=t3.medium \
  --nodes=2 \
  --nodes-min=2 \
  --nodes-max=4 \
  --node-volume-size=20 \
  --managed \
  --asg-access \
  --external-dns-access \
  --full-ecr-access \
  --appmesh-access \
  --alb-ingress-access
```

### SSHアクセスを無効にする利点

- **セキュリティ向上**: 外部からの不正アクセスリスクを削減
- **運用の簡素化**: Kubernetesの通常運用ではkubectlコマンドで十分
- **ベストプラクティス**: 本番環境では多くの場合SSHアクセスを無効化

## キーペアの作成方法

SSHアクセスが必要な場合は、以下のコマンドでキーペアを作成します：

```bash
# キーペアの作成（秘密鍵をローカルに保存）
aws ec2 create-key-pair \
  --key-name kube-demo \
  --region us-east-1 \
  --query "KeyMaterial" \
  --output text > kube-demo.pem

# 秘密鍵のパーミッション設定
chmod 400 kube-demo.pem
```

## まとめ

- 開発環境やデバッグが必要な場合はSSHアクセスを有効化
- 本番環境では基本的にSSHアクセスは無効化を推奨
- Kubernetesの運用はkubectlコマンドで行うのが基本