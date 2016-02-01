
# (defun name arguments body ...)

defun is a function.  
it define the function, and return a defined function.  
first argument is name for define function.  
second argument is unevaluated symbol list.  
it will be used for arguments.  
after of second arguments are procedure. those are run at time that call.  

	(defun hello (lisy name)
	  (print (+ "hello " name)))

## arguments

defined function with function of **lambda** has variable length arguments same as native function.  
so if you want you can ignore the some arguments.  
but, jam has not support about that get of inputted all arguments yet.  
so that, jam cannot get the argument over argument size.  

	(defun add (lisy a b c)
	  (print (+ a b c)))
	  
	(add 1 2 3 4 5)

## lexical scope

a made function by function of **defun** has lexical scope.  
so you can use idea of closure.

	(defun person (lisy name)
	  (lambda (lisy)
	    (print (+ "im " name))))
		
	(setq jam (person "jam"))
	
	(jam)

## after sentence

this is same as this code.  

	(setf name 
	  (lambda (lisy arguments)
		 body ...)



<!-- > (defun symbol arguments body...) -->

<!-- function defun will define a function. it get function name, argument names list and some procedures.   -->
<!-- function is defined on the current scope.   -->

<!-- defun関数は他の多くの言語の名前付き関数定義のシンタックスのように振る舞います。   -->
<!-- まずは実際のコードを覗いてみたほうが理解が早いでしょう。   -->
<!-- 下のコードは名前を入力すると事前に用意した文章と連結しコンソールに出力する関数です。   -->

<!--     << (defun hello (lisy name) (print (+ "hello " name))) -->
<!--     << (hello "your name") -->
<!--     >> hello your name -->

<!-- this will return the function then defined. so you can use quickly it. -->

<!-- defunはsetqなどと同様に評価後に定義された関数を返します。 -->

<!--     << ((defun hello (lisy) (print "hello")) -->
<!--     >> hello -->


<!-- defined function has lexical scope.    -->
<!-- so you can make the closure.   -->
<!-- and another value can overwrite to closures value with use the function setf.   -->
<!-- i did write example about it.   -->

<!-- lambda同様に定義された関数はレキシカルスコープを持ちます。   -->
<!-- そのため定義時のスコープを保持したクロージャの作成が可能です。   -->
<!-- また、jamの値はインバージョンなので、例にもれず、setfなどを使いクロージャが持つ値を変更することができます。   -->

<!--     << (defun make-someone (lisy name) -->
<!--     <<   (lambda (lisy) (print name))) -->
<!--     << (setq you (make-someone "you")) -->
<!--     << (print (you)) -->
<!--     >> you -->
<!--     << (setf (you) "me") -->
<!--     << (print (you)) -->
<!--     >> me -->
