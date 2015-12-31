> (defun symbol arguments body...)

defun関数は他の多くの言語の名前付き関数定義のシンタックスのように振る舞います。  
まずは実際のコードを覗いてみたほうが理解が早いでしょう。  
下のコードは名前を入力すると事前に用意した文章と連結しコンソールに出力する関数です。  

    << (defun hello (lisy name) (print (+ "hello " name)))
    << (hello "your name")
    >> hello your name

