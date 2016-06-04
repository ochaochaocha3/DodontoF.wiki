# v1.48.07 SaveDirInfo.new() を呼んでいる場所

## DodontoFServer.rb:5712
```ruby
server = DodontoFServer.new(SaveDirInfo.new(), cgiParams)
```

## DodontoFServerMySqlKai.rb:5879
```ruby
server = DodontoFServer_MySqlKai.new(SaveDirInfo.new(), cgiParams)
```

## src_ruby/fileUploader.rb:64
```ruby
saveDirInfo = SaveDirInfo.new(saveDataDirIndex, $saveDataMaxCount, $SAVE_DATA_DIR)
```

## src_ruby/splitImageTagInfo.rb:15
```ruby
super(SaveDirInfo.new(), {"room" => 1})
```

# メモ
* FileUploaderで第2、3引数を使っている。
* FileUploaderのはローカル変数
* SplitImageTagInfoクラスはDodontoFServerを継承
* 実質DodontoFServer（MySqlKai）だけしか保持していないので `@saveDirInfo` を探す