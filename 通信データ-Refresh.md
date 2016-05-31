リフレッシュ関連のコマンド。

# refresh

## 入力

* **rIndex**: `this.refreshIndex`
* **name**: `userName`
* **times**: `this.lastUpdateTimes`
    * **map**: `0`
    * **characters**: `0`
    * **chatMessageDataLog**: `0`
    * **time**: `0`
    * **effects**: `0`
    * **playRoomInfo**: `0`
    * **record**: `0`
    * **recordIndex**: `0`

## 出力

```ruby
receiver.analyzeRefreshResponse

      saveData["warning"] = {"key" => "canNotRefreshBecauseMentenanceNow" "params" => []}

      refreshOnce(saveData)

      saveData['lastUpdateTimes'] = @lastUpdateTimes
      saveData['refreshIndex'] = refreshIndex
      saveData['loginUserInfo'] = loginUserInfo

      saveData['isFirstChatRefresh'] = isFirstChatRefresh
```
