画像関連のコマンド。

# changeImageTags

## 入力
```actionscript
//changeImageTags(data:Object)
```

# 出力
なし。

# sendFileBytesUpload

## 入力
```actionscript
sendFileBytesUpload(fileReference:FileReference
commandName:String
data:Object = null
resultFunction:Function = null):void {
    data["fileData"] = fileReference.data;
    data["fileName"] = fileReference.name;
    
    var obj:Object = getParamObject(commandName data);
```

## 出力
（執筆中）

# uploadImageData

## 出力
（執筆中）

## 出力
```ruby
result["resultText"]=> "OK"
```

# deleteImage

## 入力
* **imageUrlList**: `imageUrlList`

## 出力
（執筆中）
