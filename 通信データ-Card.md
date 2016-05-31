カード関連のコマンド。

# initCards

## 入力
* **cardTypeInfos**: `cardTypes`

## 出力
（執筆中）

# addCard

## 入力
* **isText**: `true`
* **imageName**: `imageName`
* **imageNameBack**: `imageNameBack`
* **mountName**: `"messageCard"`
* **isUpDown**: `false`
* **canDelete**: `true`
* **canRewrite**: `true`
* **x**: `x`
* **y**: `y`

## 出力
なし。

# addCardZone

## 入力
* **owner**: `ownerId`
* **ownerName**: `ownerName`
* **x**: `x`
* **y**: `y`

## 出力
なし。

# addCardRankerCard

## 入力
* **isText**: `false`
* **imageName**: `imageName`
* **imageNameBack**: `imageNameBack`
* **mountName**: `"CardRanker"`
* **isUpDown**: `false`
* **canDelete**: `true`
* **x**: `x`
* **y**: `y`
* **isBack**: `false`
* **isOpen**: `true`

## 出力
なし。

# drawCard

## 入力
* **isOpen**: `isOpen`
* **mountName**: `mountName`
* **owner**: `owner`
* **ownerName**: `ownerName`
* **x**: `x`
* **y**: `y`
* **imgId**: `imgId`
* **count**: `count`

## 出力
なし。

# drawTargetCard

## 入力
* **owner**: `ownerId`
* **ownerName**: `ownerName`
* **mountId**: `mountId`
* **mountName**: `mountName`
* **targetCardId**: `targetCardId`
* **x**: `x`
* **y**: `y`

## 出力
（執筆中）

# drawTargetTrushCard

## 入力
* **mountName**: `mountName`
* **targetCardId**: `targetCardId`
* **x**: `x`
* **y**: `y`
* **mountId**: `mountId`

## 出力
（執筆中）

# returnCard

## 入力
* **mountName**: `mountName`
* **x**: `x`
* **y**: `y`
* **imgId**: `id_`

## 出力
なし。

# shuffleCards

## 入力
* **mountName**: `mountName`
* **mountId**: `id\_`
* **isShuffle**: `isShuffle`

## 出力
なし。

# shuffleOnlyMountCards

## 入力
* **mountName**: `mountName`
* **mountId**: `id_`

## 出力
（執筆中）

# shuffleForNextRandomDungeon

## 入力
* **mountName**: `mountName`
* **mountId**: `mountId`

## 出力
（執筆中）

# returnCardToMount

## 入力
* **returnCardId**: `targetCardId`
* **mountName**: `mountName`
* **cardMountId**: `id_`

## 出力
なし。

# dumpTrushCards

## 入力
* **dumpedCardId**: `targetCardId`
* **mountName**: `mountName`
* **trushMountId**: `id_`

## 出力
なし。

# getMountCardInfos

## 入力
* **mountName**: `mountName`
* **mountId**: `mountId`

## 出力
（執筆中）

# getTrushMountCardInfos

## 入力
* **mountName**: `mountName`
* **mountId**: `mountId`

## 出力
（執筆中）

# getCardList

## 入力
* **mountName**: `mountName`

## 出力
（執筆中）
