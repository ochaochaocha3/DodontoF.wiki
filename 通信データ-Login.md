ログインに関連するコマンドの通信データ。

# getLoginInfo

## 入力

| キー | 値 |
|------|----|
| uniqueId | `uniqueId` |

## 出力

| キー | 値 |
|------|----|
| loginMessage | `loginMessage` |
| cardInfos | `cardInfos` |
| isDiceBotOn | `$isDiceBotOn` |
| uniqueId | `uniqueId` |
| refreshTimeout | `$refreshTimeout` |
| refreshInterval | `getRefreshInterval()` |
| isCommet | `$isCommet` |
| version | `$version` |
| playRoomMaxNumber | `($saveDataMaxCount - 1)` |
| warning | `getLoginWarning()` |
| playRoomGetRangeMax | `$playRoomGetRangeMax` |
| allLoginCount | `allLoginCount.to_i` |
| limitLoginCount | `$limitLoginCount` |
| loginUserCountList | `loginUserCountList` |
| maxLoginCount | `$aboutMaxLoginCount.to_i` |
| skinImage | `$skinImage` |
| isPaformanceMonitor | `$isPaformanceMonitor` |
| fps | `$fps` |
| loginTimeLimitSecond | `$loginTimeLimitSecond` |
| removeOldPlayRoomLimitDays | `$removeOldPlayRoomLimitDays` |
| canTalk | `$canTalk` |
| retryCountLimit | `$retryCountLimit` |
| imageUploadDirInfo | `{$localUploadDirMarker: $imageUploadDir}` |
| mapMaxWidth | `$mapMaxWidth` |
| mapMaxHeigth | `$mapMaxHeigth` |
| diceBotInfos | `diceBotInfos` |
| isNeedCreatePassword | `(not $createPlayRoomPassword.empty?)` |
| defaultUserNames | `$defaultUserNames` |
| drawLineCountLimit | `$drawLineCountLimit` |
| logoutUrl | `$logoutUrl` |
| languages | `getLanguages()` |
| canUseExternalImageModeOn | `$canUseExternalImageModeOn` |
| characterInfoToolTipMax | `[$characterInfoToolTipMaxWidth, $characterInfoToolTipMaxHeight]` |
| isAskRemoveRoomWhenLogout | `$isAskRemoveRoomWhenLogout` |

# checkRoomStatus

## 入力

| キー | 値 |
|------|----|
| roomNumber | `roomNumber` |
| adminPassword | `adminPassword` |

## 出力

| キー | 値 |
|------|----|
| isRoomExist | `isExistPlayRoomInfo` |
| roomName | `playRoomName` |
| roomNumber | `roomNumber` |
| chatChannelNames | `chatChannelNames` |
| canUseExternalImage | `canUseExternalImage` |
| canVisit | `canVisit` |
| isPasswordLocked | `isPasswordLocked` |
| isMentenanceModeOn | `isMentenanceModeOn` |
| isWelcomeMessageOn | `isWelcomeMessageOn` |

# loginPassword

## 入力

| キー | 値 |
|------|----|
| roomNumber | `roomNumber` |
| password | `password` |
| visiterMode | `visiterMode` |

## 出力

| キー | 値 |
|------|----|
| resultText | `''` |
| visiterMode | `false` |
| roomNumber | `roomNumber` |

# logout

## 入力

| キー | 値 |
|------|----|
| uniqueId | `uniqueId` |

## 出力
戻り値なし。
