# EKSノードへのSSH接続方法

## 前提条件

1. ノードグループ作成時に`--ssh-access`と`--ssh-public-key=kube-demo`を指定済み
2. AWS EC2で`kube-demo`キーペアを作成済み
3. 秘密鍵（kube-demo.pem）をローカルに保存済み(キーペア作成したときに自動的にダウンロードされる)


## ステップ1: ノードのIPアドレスを確認

### 方法1: kubectlを使用
```bash
# ノード一覧とIPアドレスを確認
kubectl get nodes -o wide

# 出力例：
# NAME                             STATUS   ROLES    AGE   VERSION   INTERNAL-IP    EXTERNAL-IP
# ip-192-168-10-123.ec2.internal  Ready    <none>   10m   v1.27.1   192.168.10.123 54.123.45.67
# ip-192-168-20-234.ec2.internal  Ready    <none>   10m   v1.27.1   192.168.20.234 54.234.56.78
```

### 方法2: AWS CLIを使用
```bash
# EC2インスタンス一覧を確認
aws ec2 describe-instances \
  --region us-east-1 \
  --filters "Name=tag:eks:nodegroup-name,Values=eksdemo1-ng-public1" \
  --query "Reservations[*].Instances[*].[InstanceId,PublicIpAddress,PrivateIpAddress,State.Name]" \
  --output table
```

## ステップ2: セキュリティグループの確認

```bash
# ノードのセキュリティグループを確認
aws ec2 describe-instances \
  --region us-east-1 \
  --filters "Name=tag:eks:nodegroup-name,Values=eksdemo1-ng-public1" \
  --query "Reservations[*].Instances[*].SecurityGroups[*].[GroupId,GroupName]" \
  --output table
```

SSH（ポート22）が許可されているか確認：
```bash
# セキュリティグループのルールを確認
aws ec2 describe-security-groups \
  --region us-east-1 \
  --group-ids <セキュリティグループID> \
  --query "SecurityGroups[*].IpPermissions[?FromPort==\`22\`]"
```

## ステップ3: SSH接続

### パブリックIPを使用した接続
```bash
# 秘密鍵のパーミッションを設定
chmod 400 kube-demo.pem

# SSH接続（EC2ユーザーはec2-user）
ssh -i kube-demo.pem ec2-user@<パブリックIP>

# 例：
ssh -i kube-demo.pem ec2-user@54.123.45.67
```

### プライベートIPを使用した接続（踏み台サーバー経由）
```bash
# 踏み台サーバー経由でプライベートIPに接続
ssh -i kube-demo.pem -o ProxyCommand="ssh -i kube-demo.pem ec2-user@<踏み台サーバーIP> -W %h:%p" ec2-user@<プライベートIP>
```

## ステップ4: 接続後の確認

```bash
# ノード上で実行
# Kubernetesのバージョン確認
kubelet --version

# 実行中のコンテナを確認
sudo docker ps
# または
sudo crictl ps

# ノードの状態を確認
systemctl status kubelet
```

## トラブルシューティング

### 接続できない場合の確認事項

1. **セキュリティグループ**
   ```bash
   # SSH（22番ポート）が許可されているか確認
   # 必要に応じてルールを追加
   aws ec2 authorize-security-group-ingress \
     --region us-east-1 \
     --group-id <セキュリティグループID> \
     --protocol tcp \
     --port 22 \
     --cidr <あなたのIPアドレス>/32
   ```

2. **キーペアの確認**
   ```bash
   # キーペアが正しいか確認
   aws ec2 describe-key-pairs --region us-east-1 --key-names kube-demo
   ```

3. **ネットワークACL**
   - VPCのネットワークACLがSSHトラフィックを許可しているか確認

### よくあるエラーと対処法

1. **Permission denied (publickey)**
   - 秘密鍵のパスが正しいか確認
   - 秘密鍵のパーミッションが400か確認

2. **Connection timed out**
   - セキュリティグループでSSHが許可されているか確認
   - パブリックIPが割り当てられているか確認
   - ネットワークACLの設定を確認

3. **Host key verification failed**
   ```bash
   # known_hostsから該当エントリを削除
   ssh-keygen -R <IPアドレス>
   ```

## セキュリティのベストプラクティス

1. **IPアドレス制限**
   - セキュリティグループで特定のIPからのみSSHを許可

2. **踏み台サーバーの使用**
   - 直接ノードにアクセスせず、踏み台サーバー経由で接続

3. **Session Managerの使用**
   - AWS Systems Manager Session Managerを使用してSSHキー不要で接続

4. **監査ログ**
   - CloudTrailでSSHアクセスを監査

## まとめ

- EKSノードへのSSH接続は`ec2-user`ユーザーで行う
- セキュリティグループの設定確認が重要
- 本番環境では直接SSH接続よりSession Managerの使用を推奨