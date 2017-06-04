Emacs Lisp に不滿を持つたら書く項では， Emacs Lisp を使つてゐて不滿が生じたらそれを書く．

# progn

名前の由來がわからない． `prog` は program の略なのか？ S 式のかたまりを program と呼ぶのか？

# prog1, prog2

なぜ 2 までしか用意されてゐないのか．なぜ 1 始まりなのか．

# elt

名前の由來がわからない．

# aset

名前の由來がわからない．

# princ

名前の由來がわからない． print と關係があるのか．もしさうだとしたら， c は何か．

# defvar

`(setq a 3)` は Ruby ならば `a = 4` となる．他方， `(defvar a 3)` は Ruby ならば `a = a || 3` となる．私には Ruby の記法の方が自然に思へる． `setq` と `defvar` は破壞的かだけが違ひであり，代入であるのは同じなので，違ふ關數で實現するのは奇妙に思へる．

# list の特性

單純な構造が利點だとよく聞くが，それの何が良いのかがわからない．

# vector

何のためにあるのか，いつ使ふのかわからない．

# elt と nth

`(elt (list 1 2 3) 2)` と `(nth 2 (list 1 2 3))` は同じ值を返す．なぜこんな variation があるのか．

# makunbound

`mak` は「 make 」の意味なのか？

# cdr, cddr, cdddr, ...

有限箇しか用意されてゐないのが氣に障る．

# `equal`, `eq`

`equal` が同值性の檢定で `eq` が同一性の檢定である．記憶しづらい．末尾に `p` がつかないのも氣に障る．

# `'`

`'` で symbol を表すのに違和感がある． `'` は對で使ふものだといふ意識がある． Ruby の `:` の方が好きだ．

Shell, Ruby, PHP 等では `'` と `"` はともに文字列 literal を表す．違ひは，そのなかで變數展開をするか否か等，わづかな舉動の差に限られる．他方， Emacs Lisp では `'` と `"` は全然異なる職能を持つ．これに不滿がある．

# make-marker

marker を生成するのに專用の函數がある． Ruby ではどんな class でも class に對して `new` を呼べばその class の instance を生成できる．こちらの方が好きだ．

# symbol-value, intern

機能は對稱なのに名が對稱ではない．
