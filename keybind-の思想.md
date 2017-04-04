keybind の思想の項では，私がどんな思想によつて keybind を定めてゐるかを記す．

# 30 億の device のことは忘れる．

他者の device を觸るときのために自分の device の設定もなるべく default のままにする，といふ立場の人もゐる．しかし私は，自分の device の設定はどんどん變へる．他者の device を觸る時間よりも自分のものを觸る時間の方が十分長いからである．

# keytop に何が書いてあるかより， key がどこにあるかを重視する．

## 惡い例

Emacs で C-(f, b, p, n) で cursor を移動するのは， 

- f: forward
- b: backward
- p: previous
- n: next

といふ頭字に基づいてをり，惡い例である．

## 良い例

Vim で h, j, k, l で cursor を移動するのは，これらの key の keytop の記載を無視して key がどこにあるかを重視してをり，良い例である．

# keyboard には character と modifier だけあれば良い．

次の key は追ひ出して， modifier + character で入力する．

- 矢印
- function
- return
- escape
- home
- end
- pageup
- pagedown

# modfier に意味を持たせる．

私は modifier に次の意味を持たせてゐる：

- Ctrl: Cursor 移動，文字編輯
- Meta: Application の操作
- Super: Window manager, OS の操作
- Shift: 修飾する ( 強める，逆にする )

## Shift の使用例

| |C-|C-S-|
|:---|:---|:---|
|a|行の先頭|block の先頭|
|u|行の末尾|block の末尾|
|e|pageup|file の先頭|
|o|pagedown|file の末尾|
|r|文字削除 ( 前方 )|單語削除 ( 前方 )|
|b|文字削除 ( 後方 )|單語削除 ( 後方 )|

