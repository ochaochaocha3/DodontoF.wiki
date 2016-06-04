DodontoFServer#moveCharacterToGraveyard はより簡潔にできる。

```ruby
def moveCharacterToGraveyard(character, saveData)
  graveyard = (saveData['graveyard’] || []) + [character]
  saveData[‘graveyard’] = graveyard.last(@config.graveyardLimit)
end
```

ここに限らず、リングバッファのように配列を使う（pushして古い要素を追い出す）場合には Array#last を使えばループが不要になる。