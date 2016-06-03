カード関連

# initCards
カード初期化コマンド

## 入力
* **cardTypeInfos**
カード情報の配列。以下の要素を持ちます。
    
 * **mountName**
 カード種別名。基本はこれだけ指定すればOK.
 
以下の種別はトランプ（trump）のみ
 * **deckCount**
 使用するトランプのデッキ数。2デッキであれば、52×2枚のカードが使用されます。
 * **useLineCount**
 cards/（カード種別名）.txt のファイルで定義されたうち、何行目までのデータを使うかの指定。これでジョーカーの枚数を制御できます。
 
以下は、アリアンロッド等のランダムダンジョン専用。  
専用すぎるので詳しい説明は省きます。
 * **cardCount**
 カードの枚数
 * **jorkerCount**
 ジョーカーの枚数。

## 出力
* **result**  
成功の場合は"OK"が返ります。エラーの場合はエラーを示す言語キーワードが返ります。
* **cardExist**  
実行結果としてカードが設定されたかどうか。falseならカードなし（つまり削除）。
削除の場合、カードピックアップウィンドウを閉じるという制御を行うために取得しています。


# addCard
カード追加用のコマンド

## 入力
* **isText**  

* **imageName**  

* **imageNameBack**  

* **mountName**  

* **isUpDown**  

* **canDelete**  

* **canRewrite**  

* **x**  

* **y**  


## 出力
なし。

# addCardZone

## 入力
* **owner**  

* **ownerName**  

* **x**  

* **y**  


## 出力
なし。

# addCardRankerCard

## 入力
* **isText**  

* **imageName**  

* **imageNameBack**  

* **mountName**  

* **isUpDown**  

* **canDelete**  

* **x**  

* **y**  

* **isBack**  

* **isOpen**  


## 出力
なし。

# drawCard

## 入力
* **isOpen**  

* **mountName**  

* **owner**  

* **ownerName**  

* **x**  

* **y**  

* **imgId**  

* **count**  


## 出力
なし。

# drawTargetCard

## 入力
* **owner**  

* **ownerName**  

* **mountId**  

* **mountName**  

* **targetCardId**  

* **x**  

* **y**  


## 出力
（執筆中）

# drawTargetTrushCard

## 入力
* **mountName**  

* **targetCardId**  

* **x**  

* **y**  

* **mountId**  


## 出力
（執筆中）

# returnCard

## 入力
* **mountName**  

* **x**  

* **y**  

* **imgId**  


## 出力
なし。

# shuffleCards

## 入力
* **mountName**  

* **mountId**  

* **isShuffle**  


## 出力
なし。

# shuffleOnlyMountCards

## 入力
* **mountName**  

* **mountId**  


## 出力
（執筆中）

# shuffleForNextRandomDungeon

## 入力
* **mountName**  

* **mountId**  


## 出力
（執筆中）

# returnCardToMount

## 入力
* **returnCardId**  

* **mountName**  

* **cardMountId**  


## 出力
なし。

# dumpTrushCards

## 入力
* **dumpedCardId**  

* **mountName**  

* **trushMountId**  


## 出力
なし。

# getMountCardInfos

## 入力
* **mountName**  

* **mountId**  


## 出力
（執筆中）

# getTrushMountCardInfos

## 入力
* **mountName**  

* **mountId**  


## 出力
（執筆中）

# getCardList

## 入力
* **mountName**  


## 出力
（執筆中）
