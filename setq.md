> (setq symbol value)

setqはvalueを評価し、その結果をsymbolに代入し、代入された値を返す関数です。
この関数は引数評価の特性上、c言語や他の多くの手続き型言語の変数代入のシンタックス同様に振る舞います。
もし仮に引数symbolを動的に切り替えたい場合には関数setfを参照するといいでしょう。

    << (setq name "your name!")
    << (print name)
    >> your name!
