画像関連のコマンド。

# uploadImageData
画像ファイルのアップロード用コマンド

## 入力
* **imageFileName**  
ファイル名
* **imageData**  
アップロードする画像のバイナリデータ。
* **smallImageData**  
アップロードする画像のサムネイル表示用バイナリデータ。

## 出力
* **resultText**  
成功の場合は"OK"が返ります。エラーの場合はエラーを示す言語キーワードが返ります。

# deleteImage
画像の削除用コマンド

## 入力
* **imageUrlList**  
削除対象となる画像のURLの配列。

## 出力
* **resultText**  
成功した場合は
"N個のファイルを削除しました。"
といった実施結果のメッセージが。
失敗時はエラーメッセージが格納されます。

# getImageList

## 入力
なし。

## 出力
（執筆中）

# getImageTagsAndImageList

## 入力
なし。

## 出力
（執筆中）

# changeImageTags
画像のタグ情報の更新
## 入力
* **source**  
タグを操作する対象となる画像のURL文字列
* **tagInfo**  
以下の情報を持つハッシュ
 * **tags**  
 タグ文字列。複数個のタグを持つ場合はスペースで区切りこのデータ１つにまとめます。
 * **password**  
 画像に付与するパスワード文字列。なしの場合は空文字。

## 出力
なし。

# uploadImageUrl

## 入力
* **imageUrl**: `imageUrl`
* **tagInfo**: `tagInfo`

## 出力
（執筆中）

```actionscript
getUrlRequestForSendCommandData(params:Object):URLRequest {

var request:URLRequest = new URLRequest();
request.url = Config.getInstance().getDodontoFServerCgiUrl();
request.method = URLRequestMethod.POST;

request.contentType = "application/x-msgpack";
request.data = Utils.getMessagePack(params);

return request;
```

