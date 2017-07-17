このメソッドがあるせいで、コマンド定義をなかなかサーバーから離せない。できるだけメソッド引数でメッセージデータを渡すようにし、サーバーへの依存度を下げる。

# v1.48.07での定義
`getCgiParams` でのポカで拾えなかったWebIf用の特別な処理を入れているのがとても筋悪。Hashが手元にあれば `Hash#[]` で参照するだけなので、（ログ記録があるとはいえ）明らかに冗長。絶対に使わないようにするべき。

```ruby
  # 指定したキーの値を返す
  #
  # Web インターフェースの場合はクエリ文字列からの値の取得を試みる
  # @param [String] key キー
  # @return [Object]
  # @return [nil]
  def getRequestData(key)
    @logger.debug(key, "getRequestData key")

    valueFromCgiParams = @cgiParams[key]
    @logger.debug(@cgiParams, "@cgiParams")
    @logger.debug(valueFromCgiParams, "getRequestData valueFromCgiParams")

    unless valueFromCgiParams.nil?
      @logger.debug(valueFromCgiParams, "getRequestData result cgiParams")
      return valueFromCgiParams
    end

    return nil unless @isWebIf

    # Web インターフェースの場合
    valueWebIf = getRawCGIValue(key)

    @logger.debug(valueWebIf, "getRequestData result WebIF")
    return valueWebIf
  end
```

# v1.48.07でgetRequestDataを呼んでいるメソッド

## initialize:175
`getRequestData('room')`

```ruby
def initialize(saveDirInfo, cgiParams)
  @cgiParams = cgiParams
  @saveDirInfo = saveDirInfo

  @logger = DodontoF::Logger.instance

  roomIndexKey = "room"
  initSaveFiles( getRequestData(roomIndexKey) )
```

## getCommandSender:661

`getCommandSenderFromCommandArgs` メソッドの新設で使用しないようにできそう。

```ruby
  def getCommandSender
    if( @commandSender.nil? )
      @commandSender = getRequestData('own')
    end
    
    @logger.debug(@commandSender, "@commandSender")
    
    return @commandSender
  end
```

## analyzeCommand:739
このメソッドは使用しなくなる予定。

```ruby
def analyzeCommand
  commandName = getRequestData('cmd')
```

## analyzeWebInterfaceCatched:876, 883
このメソッドは使用しなくなる予定。

```ruby
  def analyzeWebInterfaceCatched
    @logger.debug("analyzeWebInterfaceCatched begin")
    
    @isWebIf = true
    @isJsonResult = true
    
    commandName = getRequestData('webif')
    @logger.debug(commandName, 'commandName')
    
    if( isInvalidRequestParam(commandName) )
      return nil
    end
    
    marker = getRequestData('marker')
```

## getWebIfLoginInfo:969
```ruby
  def getWebIfLoginInfo
    uniqueId = getRequestData('uniqueId')
    uniqueId ||= createUniqueId()
    return {'uniqueId' => uniqueId}
  end
```

## loginOnWebInterface:987
```ruby
  def loginOnWebInterface
    @logger.debug('loginOnWebInterface Begin')
    
    roomNumber = getRoomNumberOnWebInterface
    password = getRequestData('password')
```

## getRoomNumberOnWebInterface:1008
```ruby
  def getRoomNumberOnWebInterface
    roomNumberText = getRequestData('room')
```

## setJsonpCallBack:1027
このメソッドは使用しなくなる予定。

```ruby
  def setJsonpCallBack
    callBack = getRequestData('callback')
```

## getWebIfChatText:1081
```ruby
  def getWebIfChatText
    @logger.debug("getWebIfChatText begin")
    
    time= getWebIfRequestNumber('time', -1)
    if( time != -1 )
      saveData = getWebIfChatTextFromTime(time)
    else
      seconds = getRequestData('sec')
      saveData = getWebIfChatTextFromSecond(seconds)
    end
    
    saveData['result'] = 'OK'
    
    return saveData
  end
```

## getWebIfRequestText:1310
```ruby
  def getWebIfRequestText(key, default = '')
    text = getRequestData(key)
    
    if( text.nil? or text.empty? )
      text = default
    end
    
    return text
  end
```

## getParamsFromRequestData:1778
[[これに依存するメソッドが多い|getParamsFromRequestData]]。最終的に一切使わないように変える。

```ruby
  def getParamsFromRequestData()
    params = getRequestData('params')
    @logger.debug(params, "params")
    return params
  end
```

## save:2519
```ruby
  def save()
    isAddPlayRoomInfo = true
    extension = getRequestData('extension')
    
    addInfos = {}
    addInfos[$diceBotTableSaveKey] = getDiceTableData()
    
    saveSelectFiles($saveFiles.keys, extension, isAddPlayRoomInfo, addInfos)
  end
```

## saveMap:2535
```ruby
  def saveMap()
    extension = getRequestData('extension')
    selectTypes = ['map', 'characters']
    saveSelectFiles( selectTypes, extension)
  end
```

## getNewFileName:3537, 3539
```ruby
  #新規ファイル名。reqにroomNumberを持っていた場合、ファイル名に付加するようにする
  def getNewFileName(fileName, preFix = "")
    @newFileNameIndex ||= 0
    
    extName = getAllowedFileExtName(fileName)
    
    if( extName.nil? )
      raise "invalidFileNameExtension\t#{fileName}"
    end
    
    @logger.debug(extName, "extName")
    
    roomNumber  = getRequestData('roomNumber')
    if( roomNumber.nil? )
      roomNumber  = getRequestData('room')
    end
```