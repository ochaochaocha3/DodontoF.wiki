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
```ruby
def analyzeCommand
  commandName = getRequestData('cmd')
```