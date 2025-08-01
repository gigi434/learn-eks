# OpenID Connect (OIDC) とは

## 概要

OpenID Connect (OIDC) は、OAuth 2.0プロトコルの上に構築された認証レイヤーです。ユーザーの身元を確認し、基本的なプロフィール情報を取得するための標準的な方法を提供します。

## 主な特徴

### 1. 認証プロトコル
- OAuth 2.0は認可（Authorization）のためのプロトコル
- OIDCは認証（Authentication）のためのプロトコル
- 「誰であるか」を証明するための仕組み

### 2. IDトークン
- JWT（JSON Web Token）形式でユーザー情報を含む
- デジタル署名により改ざんを防止
- ユーザーの身元情報（claims）を含む

### 3. 標準化されたエンドポイント
- Authorization Endpoint: 認証開始
- Token Endpoint: トークン取得
- UserInfo Endpoint: ユーザー情報取得
- Discovery Endpoint: 設定情報取得

## EKSでのOIDCの役割

### IRSA (IAM Roles for Service Accounts)
EKSでは、OIDCプロバイダーを使用してKubernetesのServiceAccountとAWS IAMロールを紐付けます。

```
[Kubernetes Pod] 
    ↓ 
[ServiceAccount + OIDCトークン] 
    ↓ 
[AWS IAM (OIDCプロバイダーで検証)] 
    ↓ 
[IAMロールの引き受け] 
    ↓ 
[AWSサービスへのアクセス]
```

### 動作の流れ

1. **Podの起動**
   - ServiceAccountが割り当てられたPodが起動
   - EKSがOIDCトークンを自動的に生成

2. **トークンの注入**
   - トークンがPod内のファイルシステムにマウント
   - 環境変数でトークンの場所が指定される

3. **AWS APIコール**
   - AWS SDKがトークンを読み取り
   - AssumeRoleWithWebIdentityを使用してIAMロールを引き受け

4. **認証と認可**
   - AWS IAMがOIDCプロバイダーでトークンを検証
   - 検証成功後、一時的なAWS認証情報を発行

## メリット

### 1. セキュリティの向上
- EC2インスタンスプロファイルよりも細かい権限制御
- Pod単位での最小権限の実現
- 認証情報の短期間での自動ローテーション

### 2. 管理の簡素化
- 長期的な認証情報の管理が不要
- Kubernetesネイティブな方法での権限管理
- 自動的なトークン管理

### 3. 監査性の向上
- どのPodがどのAWSリソースにアクセスしたか追跡可能
- CloudTrailでの詳細なログ記録

## 実装例

### ServiceAccountの作成とIAMロールの関連付け

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-service-account
  namespace: default
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-pod-role
```

### Podでの使用

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: my-service-account
  containers:
  - name: my-container
    image: my-image
    # AWS SDKが自動的にトークンを使用
```

## まとめ

OpenID Connectは、EKS環境でセキュアかつ効率的にAWSリソースへのアクセスを管理するための重要な技術です。IRSAを通じて、Kubernetesのワークロードに対して細かい権限制御を実現し、セキュリティとコンプライアンスの要件を満たすことができます。