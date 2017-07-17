# getParamsFromRequestDataを使っていないコマンド

* clearDrawOnMap
* clearGraveyard
* deleteChatLog
* getBotTableInfos
* getDiceBotInfos
* getGraveyardCharacterData
* getImageTagsAndImageList
* getLoginInfo
* getWaitingRoomInfo
* loadAllSaveData
* removeOldPlayRoom
* save
* saveMap
* undoDrawOnMap
* uploadFile
* uploadReplayData

# コマンドではないがgetParamsFromRequestDataを使っているメソッド

* loadFromJsonData
* uploadFileBase

# 差分

```diff
--- sorted_commands.txt	2017-07-17 14:14:11.000000000 +0900
+++ commands_getParams.txt	2017-07-17 14:13:41.000000000 +0900
@@ -16,10 +16,7 @@
-clearDrawOnMap
-clearGraveyard
-deleteChatLog
@@ -28,19 +25,13 @@
-getBotTableInfos
-getDiceBotInfos
-getGraveyardCharacterData
-getImageTagsAndImageList
-getLoginInfo
-getWaitingRoomInfo
-loadAllSaveData
+loadFromJsonData
@@ -48,7 +39,6 @@
-removeOldPlayRoom
@@ -56,17 +46,13 @@
-save
-saveMap
-undoDrawOnMap
-uploadFile
+uploadFileBase
-uploadReplayData
```