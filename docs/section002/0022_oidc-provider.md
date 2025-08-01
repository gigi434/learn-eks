# IAM OIDCプロバイダー関連付け

## コマンド

```bash
eksctl utils associate-iam-oidc-provider \
    --region us-east-1 \
    --cluster eksdemo1 \
    --approve
```

## 各オプションの説明

1. **`eksctl utils associate-iam-oidc-provider`**
   - EKSクラスターのOIDC（OpenID Connect）プロバイダーをAWS IAMに登録するユーティリティコマンド

2. **`--region us-east-1`**
   - 対象クラスターのリージョンを指定

3. **`--cluster eksdemo1`**
   - OIDCプロバイダーを関連付けるクラスター名

4. **`--approve`**
   - 確認プロンプトなしで自動的に承認して実行

## IAM OIDCプロバイダーの役割

### IRSA（IAM Roles for Service Accounts）の有効化
- Kubernetes ServiceAccountとAWS IAMロールを紐付ける
- Podレベルできめ細かいAWS権限管理が可能

### 必要とされる場面
- AWS Load Balancer Controller
- EBS CSI Driver
- EFS CSI Driver
- その他のAWSサービスと連携するアドオン

### セキュリティ上の利点
- セキュアな認証メカニズムを提供
- EC2インスタンスロールではなく、Pod単位での権限制御
- 最小権限の原則に従った設計が可能

実行すると、クラスターのOIDC発行者URLがIAMに信頼されたIDプロバイダーとして登録され、PodがAWSサービスにアクセスする際の認証が可能になります。

## 確認方法

OIDCプロバイダーが正しく作成されたか確認するには：

```bash
# IAMのOIDCプロバイダー一覧を確認
aws iam list-open-id-connect-providers

# クラスターのOIDC発行者URLを確認
aws eks describe-cluster --name eksdemo1 --region us-east-1 --query "cluster.identity.oidc.issuer" --output text
```