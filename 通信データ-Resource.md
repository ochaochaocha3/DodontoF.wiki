資源（リソース）管理関連のコマンド。

# addResource
リソースの追加

## 入力
* **name**  
リソースの名前
* **value**  
リソースの個数
* **check**  
リソースの使用チェック。trueならチェックON
* **unit**  
リソースの単位

## 出力
なし。

# changeResource
リソースの変更
## 入力
* **name**  
リソースの名前
* **value**  
リソースの個数
* **check**  
リソースの使用チェック。trueならチェックON
* **unit**  
リソースの単位
* **resourceId**  
リソース管理ID。サーバで付与されます。

## 出力
なし。

# changeResourcesAll
リソースの一括変更。リソースの順番を入れ替えるのに使います。

## 入力
* **changeResourcesAll**  
以下の値の配列。
 * **name**  
リソースの名前
 * **value**  
リソースの個数
 * **check**  
リソースの使用チェック。trueならチェックON
 * **unit**  
リソースの単位
 * **resourceId**  
リソース管理ID。

## 出力
なし。

# removeResource
リソースの削除。

## 入力
* **resourceId**: `resourceId`
リソース管理ID。

## 出力
なし。
