# AWS App Meshとは

## 概要

AWS App Meshは、マイクロサービス間の通信を管理・監視するサービスメッシュです。アプリケーションコードを変更することなく、サービス間の通信を可視化し、制御できます。

## サービスメッシュとは

### 従来のマイクロサービスの課題
```
サービスA → サービスB → サービスC
    ↓           ↓           ↓
  エラー？    遅延？     障害？
```

各サービスが独自に：
- エラー処理
- リトライロジック
- タイムアウト設定
- 監視・ログ記録

### サービスメッシュによる解決
```
サービスA ← Proxy → Proxy → サービスB
              ↑        ↑
           App Mesh が制御
```

## App Meshの主要コンポーネント

### 1. 仮想サービス（Virtual Service）
- サービスの論理的な名前
- 実際のサービスへのルーティングを抽象化

### 2. 仮想ノード（Virtual Node）
- 実際のサービス（Pod、EC2、ECS タスク）を表現
- バックエンドサービスとの接続を定義

### 3. 仮想ルーター（Virtual Router）
- トラフィックのルーティングルールを定義
- 負荷分散、A/Bテスト、カナリアデプロイに使用

### 4. Envoy Proxy
- 各サービスのサイドカーとして動作
- 実際の通信を制御

## App Meshの主な機能

### 1. トラフィック管理
```yaml
# 例：カナリアデプロイ
- v1サービス: 80%のトラフィック
- v2サービス: 20%のトラフィック
```

### 2. 可観測性
- 全てのサービス間通信を可視化
- メトリクス、ログ、トレースの統一的な収集
- CloudWatch、X-Ray との統合

### 3. セキュリティ
- サービス間のmTLS（相互TLS認証）
- 暗号化された通信
- きめ細かなアクセス制御

### 4. 信頼性
```yaml
# 自動リトライ設定
retry:
  maxRetries: 3
  perRetryTimeout: 5s
  
# サーキットブレーカー
outlierDetection:
  consecutiveErrors: 5
  interval: 30s
```

## EKSでの使用例

### 1. App Mesh Controllerのインストール
```bash
# Helmを使用してインストール
helm repo add eks https://aws.github.io/eks-charts
helm install appmesh-controller eks/appmesh-controller \
  --namespace appmesh-system
```

### 2. メッシュの作成
```yaml
apiVersion: appmesh.k8s.aws/v1beta2
kind: Mesh
metadata:
  name: my-app-mesh
spec:
  namespaceSelector:
    matchLabels:
      mesh: my-app-mesh
```

### 3. 仮想ノードの定義
```yaml
apiVersion: appmesh.k8s.aws/v1beta2
kind: VirtualNode
metadata:
  name: frontend
spec:
  podSelector:
    matchLabels:
      app: frontend
  backends:
    - virtualService:
        virtualServiceRef:
          name: backend
```

## なぜ`--appmesh-access`が必要か

ノードグループ作成時の`--appmesh-access`オプションは、以下の権限を付与します：

1. **App Meshリソースの読み取り**
   - メッシュ設定の取得
   - ルーティング情報の取得

2. **CloudMapとの統合**
   - サービス検出
   - 動的なエンドポイント管理

3. **X-Rayへのトレース送信**
   - 分散トレーシング
   - パフォーマンス分析

## App Meshのメリット

### 1. 運用の簡素化
- 共通の通信ポリシーを一元管理
- アプリケーションコードからインフラロジックを分離

### 2. 段階的なロールアウト
- カナリアデプロイ
- ブルーグリーンデプロイ
- A/Bテスト

### 3. 障害の早期発見
- リアルタイムのメトリクス
- 異常なトラフィックパターンの検出

### 4. セキュリティの向上
- ゼロトラストネットワーク
- 自動的な証明書管理

## 使用する場合と使用しない場合

### 使用を検討すべき場合
- 10個以上のマイクロサービス
- 複雑なサービス間通信
- 高度なトラフィック管理が必要
- 統一的な可観測性が必要

### 使用しなくてもよい場合
- シンプルなモノリシックアプリケーション
- サービス数が少ない（3-5個）
- 既存のロードバランサーで十分

## まとめ

AWS App Meshは、マイクロサービスアーキテクチャの複雑性を管理するための強力なツールです。EKSと組み合わせることで、スケーラブルで信頼性の高いアプリケーションを構築できます。