# ⚠ 作業ディレクトリ（コマンドを実行するディレクトリ）は lepus-subql ⚠

トークンの転送量の合計を記録する例を考える

- 保存したいデータを定義する
  - トークンの転送量を記録するのでtotalTransferAmount（名前は何でも良い）を追加
  - ![lepus_schema_graphql_at_main_·_lepus-shinagawa_lepus](https://user-images.githubusercontent.com/6725960/218296720-438c634a-a4f5-45e2-aaef-8d001a967507.png)
- schema.graphからコードを生成する。schema.graphを更新したときは必ず↓を実行する
  - yarn codegen
- totalTransferAmountの計算方法をmappingHandlers.tsに実装する
  - ![lepus_mappingHandlers_ts_at_main_·_lepus-shinagawa_lepus](https://user-images.githubusercontent.com/6725960/218296991-5f8e4908-9f96-4303-85f9-d37f800404fd.png)
- ビルドする
  - yarn build
- 各種サービスを起動する。ビルドしただけでは反映されないので、ビルドするたびに実行する
  - docker compose down
  - docker compose up -d
- 保存されているデータを確認する
  - http://localhost:3001
  - 画面左に↓を入力し画面中央の三角ボタンを押して、画面右に情報が表示されることを確認
```graphql
{
  query{
    accounts(first: 10){
      nodes{
        id
        totalTransferAmount
      }
    }
  }
}
```

