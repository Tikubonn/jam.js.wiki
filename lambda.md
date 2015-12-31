> (lambda arguments body...)

lambda関数は未評価変数をまとめたリストargumentsと、  
複数の処理の手続きであるbodyを元に関数を生成する関数です。  
引数argumentsは多くの言語では定義する関数の引数と呼ばれます。  
未評価変数のリストを生成する手段としては関数lisyが最も簡便ですが、  
リストの中身が結果的に未評価変数であるのならば、どのような手段でも構いません。  
以下の例では名前を与えられると、事前に用意した文章と連結し、printする関数を定義します。  
また、さらにもうひとつの例ではlambdaを用いて生成した関数を引数を与えて呼び出しています。  

    << (lambda (lisy name) (print (+ "hello " name)))

    << ((lambda (lisy name) (print (+ "hello " name))) "your name")
    >> hello your name

    << (funcall (lambda (lisy name) (print (+ "hello " name))) "your name")
    >> hello your name
