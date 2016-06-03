カットインや立ち絵などのエフェクト関連のコマンド。

# addEffect
エフェクトの追加
## 入力
カットインの場合
* **message**  
カットイン名
* **source**  
画像のリンク
* **soundSource**  
音声のリンク。未指定の場合は空文字
* **isSoundLoop**  
音をループするか。trueならループする。
* **volume**  
音量
* **isTail**  
チャットの末尾がカットイン名称と一致で発動対象とするかどうか。trueなら末尾一致でカットイン起動。
* **width**  
横幅
* **height**  
高さ
* **position**  
カットインを表示する位置。文字列データ。  
up,left / up,right / up / center / right / left の6方向。
* **displaySeconds**  
カットインを表示する時間（秒）
* **cutInTag**  
カットインに付けるタグ名。  
同一のタグ名のカットインが後から起動した場合、先に起動していた方が終了します。
  
立ち絵の場合
* **type**  
エフェクトの種別識別。立ち絵の場合、standingGraphicInfos固定
* **name**  
カットイン名
* **state**  
表情名
* **source**  
画像のURL
* **mirrored**  
画像を左右反転（鏡表示）表示するか。trueなら反転。
* **leftIndex**  
立ち絵の左端からの位置（0～12）
* **motion**  
立ち絵に掛ける効果。文字列で指定。zoom：拡大～縮小を繰り返す、shake：小刻みに縦揺れ、walk：上下左右にゆるやかに揺れる。

## 出力
なし。


# changeEffect
エフェクトの変更
## 入力
addEffectと同一。

## 出力
なし。

# changeEffectsAll

## 入力
エフェクトの一括変更。順番を入れ替えるのに使用。  
変更するエフェクトの情報の配列。個々の情報はaddEffectと同一。


## 出力
なし。

# removeEffect

## 入力
* **effectIds**  
エフェクト管理ID。サーバで付与されます。
## 出力
なし。
