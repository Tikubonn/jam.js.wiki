
# (lambda arguments body...)

**lambda** is a function of making a function, and it has variable length arguments.  
after called, this return a function made from inputted arguments.  

this first argument is unevaluated symbols list.  
i recommend use the function of **lisy** to making unevaluated symbols list, because it is most easier.  
this about is same as to many other functions that need unevaluated symbols list.  

this function get processings from after the first arguments.  
made function will run it with the argument's values when called.  

	(print 
	  (lambda hello (lisy name)
	    (print (+ "hello " name))))

## about calling

you can call a made function with using **funcall**, **apply** or other functions.  
and, if you want, you can call with syntax, but i not recommend it, because it readablity is low.  

	(funcall 
	  (lambda (lisy name)
	    (print (+ "hello " name))) "jam")
		
	((lambda (lisy name)
		(print (+ "hello " name))) "jam")

<!-- > (lambda arguments body...) -->

<!-- lambda関数は未評価変数をまとめたリストargumentsと、   -->
<!-- 複数の処理の手続きであるbodyを元に関数を生成する関数です。   -->
<!-- 引数argumentsは多くの言語では定義する関数の引数と呼ばれます。   -->
<!-- 未評価変数のリストを生成する手段としては関数lisyが最も簡便ですが、   -->
<!-- リストの中身が結果的に未評価変数であるのならば、どのような手段でも構いません。   -->
<!-- 以下の例では名前を与えられると、事前に用意した文章と連結し、printする関数を定義します。   -->
<!-- また、さらにもうひとつの例ではlambdaを用いて生成した関数を引数を与えて呼び出しています。   -->

<!--     << (lambda (lisy name) (print (+ "hello " name))) -->

<!--     << ((lambda (lisy name) (print (+ "hello " name))) "your name") -->
<!--     >> hello your name -->

<!--     << (funcall (lambda (lisy name) (print (+ "hello " name))) "your name") -->
<!--     >> hello your name -->
