ログインに関連するコマンドの通信データ。

# getLoginInfo

## 入力

* **uniqueId**: ユーザー識別ID。空文字を指定した場合はサーバから新たなユーザー識別IDが戻ります。指定した場合は指定値がそのまま戻ります。

## 出力

* **loginMessage**: ログイン画面に表示されるメッセージ文字列
* **cardInfos**: カードの各種情報（カード名、カード識別子 のハッシュ値の配列）
* **isDiceBotOn**: ダイスボット選択を表示するかしないかのフラグ。falseなら表示されない
* **uniqueId**: ユーザー識別ID。入力のuniqueIdが空の場合はサーバで新規に生成されます。
* **refreshTimeout**: 定期更新（refresh）のタイムアウト時間（秒）
* **refreshInterval**: 定期更新（refresh）の実行頻度（秒）
* **isCommet**: 定期更新（refresh）時に、サーバで更新を待つか、待たずに即座に応答を返すかのフラグ。falseなら待たない。
* **version**: サーバのバージョンを示す文字列。クライアント側と一致しているかを検証するのに使います。
* **playRoomMaxNumber**: 部屋の最大番号。部屋番号は0スタートのため、最小値は0（1部屋の場合）。
* **warning**: ログイン人数が上限を超えたなどのワーニングがある場合、情報が格納されます。エラーがない場合にはから文字となります。
* **playRoomGetRangeMax**: `$playRoomGetRangeMax`
* **allLoginCount**: `allLoginCount.to_i`
* **limitLoginCount**: `$limitLoginCount`
* **loginUserCountList**: `loginUserCountList`
* **maxLoginCount**: `$aboutMaxLoginCount.to_i`
* **skinImage**: `$skinImage`
* **isPaformanceMonitor**: `$isPaformanceMonitor`
* **fps**: `$fps`
* **loginTimeLimitSecond**: `$loginTimeLimitSecond`
* **removeOldPlayRoomLimitDays**: `$removeOldPlayRoomLimitDays`
* **canTalk**: `$canTalk`
* **retryCountLimit**: `$retryCountLimit`
* **imageUploadDirInfo**: `{$localUploadDirMarker: $imageUploadDir}`
* **mapMaxWidth**: `$mapMaxWidth`
* **mapMaxHeigth**: `$mapMaxHeigth`
* **diceBotInfos**: `diceBotInfos`
* **isNeedCreatePassword**: `(not $createPlayRoomPassword.empty?)`
* **defaultUserNames**: `$defaultUserNames`
* **drawLineCountLimit**: `$drawLineCountLimit`
* **logoutUrl**: `$logoutUrl`
* **languages**: `getLanguages()`
* **canUseExternalImageModeOn**: `$canUseExternalImageModeOn`
* **characterInfoToolTipMax**: `[$characterInfoToolTipMaxWidth, $characterInfoToolTipMaxHeight]`
* **isAskRemoveRoomWhenLogout**: `$isAskRemoveRoomWhenLogout`

# checkRoomStatus

## 入力

* **roomNumber**: `roomNumber`
* **adminPassword**: `adminPassword`

## 出力

* **isRoomExist**: `isExistPlayRoomInfo`
* **roomName**: `playRoomName`
* **roomNumber**: `roomNumber`
* **chatChannelNames**: `chatChannelNames`
* **canUseExternalImage**: `canUseExternalImage`
* **canVisit**: `canVisit`
* **isPasswordLocked**: `isPasswordLocked`
* **isMentenanceModeOn**: `isMentenanceModeOn`
* **isWelcomeMessageOn**: `isWelcomeMessageOn`

# loginPassword

## 入力

* **roomNumber**: `roomNumber`
* **password**: `password`
* **visiterMode**: `visiterMode`

## 出力

* **resultText**: `''`
* **visiterMode**: `false`
* **roomNumber**: `roomNumber`

# logout

## 入力

* **uniqueId**: `uniqueId`

## 出力
なし。