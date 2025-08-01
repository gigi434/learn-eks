# EKSクラスター作成コマンド

## コマンド

```bash
eksctl create cluster --name=eksdemo1 \
                      --region=us-east-1 \
                      --zones=us-east-1a,us-east-1b \
                      --without-nodegroup
```

## 各オプションの意味

1. **`eksctl create cluster`** - EKSクラスターを作成するコマンド

2. **`--name=eksdemo1`** - クラスター名を「eksdemo1」に設定

3. **`--region=us-east-1`** - AWSリージョンを米国東部（バージニア北部）に設定

4. **`--zones=us-east-1a,us-east-1b`** - クラスターを展開するアベイラビリティーゾーンを指定（us-east-1aとus-east-1bの2つのゾーン）

5. **`--without-nodegroup`** - 初期ノードグループを作成しない設定
   - 通常、クラスター作成時に自動的にワーカーノードのグループが作成される
   - このオプションを使うとコントロールプレーンのみが作成される
   - ワーカーノードは後で別途追加する必要がある
   - Fargateプロファイルを使用したり、カスタマイズしたノードグループを追加したい場合に便利

## トラブルシューティング

### eksctl get clustersでクラスターが表示されない場合

デフォルトリージョンと異なるリージョンにクラスターを作成した場合、明示的にリージョンを指定する必要があります：

```bash
# リージョンを指定して確認
eksctl get clusters --region=us-east-1

# デフォルトリージョンの確認
aws configure get region

# 環境変数でリージョンを設定
export AWS_DEFAULT_REGION=us-east-1
```

### kubectl get nodesでノードが表示されない場合

`--without-nodegroup`オプションを使用してクラスターを作成した場合、ワーカーノードは存在しません。これは正常な動作です。ノードグループまたはFargateプロファイルを別途追加する必要があります。