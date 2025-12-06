# FastAPIによるDDD構成のAPIサンプル
Pythonのフレームワーク「FastAPI」およびDDD（ドメイン駆動設計）によるバックエンドAPI開発用のサンプルです。  
  
<br />
  
## 要件
Python: 3.14.0  
FastAPI: latest（0.122.0）  
uvicorn: latest（0.38.0）  
pydantic: latest（2.12.5）  
gunicorn: latest（23.0.0）※複数ワーカー利用の場合  
  
### - 開発用 -  
ruff: latest  
mypy: latest  
pytest: latest  
httpx: latest  
pytest-asyncio: latest  
pytest-mock: latest  
  
<br />
  
## DDDのディレクトリ構成　　
ディレクトリ構成としてはDDDの思想に基づいたレイヤードアーキテクチャを採用しています。  
  
```
/src
 ├── /myapp
 |    ├── /application（アプリケーション層）
 |    |    ├── /context（独立した値を持たせるためのコンテキスト変数）
 |    |    └── /usecase（ユースケース層）
 |    |
 |    ├── /di（依存注入によってユースケースのインスタンスをまとめる）
 |    |
 |    ├── /domain（ドメイン層）
 |    |    ├── entity（ドメインモデルの定義）
 |    |    ├── ValueObject（意味のある値を扱うためのオブジェクト定義）
 |    |    ├── repository（リポジトリのインターフェース定義）
 |    |    └── （仮）service（外部サービスのインターフェース定義）
 |    |
 |    ├── /infrastructure（インフラストラクチャー層）
 |    |    ├── /database（データベース設定）
 |    |    ├── /logger（ロガーの実装）
 |    |    ├── /persistence（リポジトリの実装。DB操作による永続化層。）
 |    |    ├── （仮）/cache（キャッシュを含めたリポジトリの実装。インターフェースはリポジトリと同一。）
 |    |    └── （仮）/externalapi（外部サービスの実装）
 |    |
 |    └── /presentation（プレゼンテーション層）
 |         ├── /exception（カスタム例外定義）
 |         ├── /handler（ハンドラー層）
 |         ├── /middleware（ミドルウェア定義）
 |         ├── /router（ルーター定義）
 |         └── /schema（APIの入出力の仕様を決めるスキーマ定義）
 |
 └── /tests（テストコード用ディレクトリ）
```
> <span style="color:red">※（仮）のものは将来的に追加する想定の例</span>  
  
</br>
  
### APIの作成手順  
  1. ドメインの定義  
    ドメイン層に値オブジェクト、エンティティ、リポジトリの抽象クラスを定義。  
  
  2. リポジトリの実装  
    インフラストラクチャ層にリポジトリの実装を定義。  
  
  3. スキーマの定義  
    APIの入出力の仕様を決めるスキーマを定義。  

  4. ユースケースの定義  
    アプリケーション層にユースケースを定義。  
  
  5. DIコンテナの作成  
    DIコンテナにユースケースのインスタンスを作成  

  6. ハンドラーの定義  
    プレゼンテーション層にハンドラーを定義。  
  
  6. ルーター設定  
    ハンドラー定義を用いてルーター設定を追加。  
  
<br />

## ローカル開発環境構築
### 1. 環境変数ファイルをリネーム
```
cp ./.env.example ./.env
```  
  
### 2. コンテナのビルドと起動
```
docker compose build --no-cache
docker compose up -d
```  
  
### 3. コンテナの停止・削除
```
docker compose down
```  
  
<br />
  
## コード修正後に使うコマンド
ローカルサーバー起動中に以下のコマンドを実行可能です。  
  
### 1. フォーマット修正
```
docker compose exec fastapi poetry run ruff format .  
docker compose exec fastapi poetry run ruff check . --select I --fix  
```  
  
### 2. 静的コード解析
```
docker compose exec fastapi poetry run ruff check .  
```  
  
### 3. 型チェック
```
docker compose exec fastapi poetry run mypy .  
```  
  
### 4. テストコード実行
・unitテスト実行
```
docker compose exec fastapi poetry run pytest -m unit  
```  
・integrationテスト実行
```
docker compose exec fastapi poetry run pytest -m integration  
```  
  
<br />
  
## 本番環境用のコンテナについて
本番環境用Dockerコンテナをローカルでビルドして確認したい場合は、以下の手順で行って下さい。  
  
### 1. Dockerコンテナのビルド
以下のコマンドを実行し、Dockerコンテナをビルドします。  
```
docker build --no-cache --build-arg TEST_VALUE='PROD-VALUE' -f ./deploy/docker/prod/Dockerfile -t fastapi-domain-api:latest .  
```  
> 今回は環境変数「TEST_VALUE」を必須項目にしているため、パラメータで渡しています。  
  
> タグは「latest」にしてますが、本番環境ではバージョンを指定して下さい。  
  
### 2. Dockerコンテナの起動
以下のコマンドを実行し、Dockerコンテナを起動します。  
```
docker run -d -p 80:9004 fastapi-domain-api:latest  
```  
> Dockerコンテナ起動後のエンドポイント「http://localhost」  
  
<br />
  
## 参考記事  
[・PythonのFastAPIでDDD（ドメイン駆動設計）構成のバックエンドAPIを開発する方法まとめ](https://tomoyuki65.com/how-to-develop-api-with-ddd-using-fastapi-in-python)  
  