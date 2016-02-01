
# (print value)

print is a function.  
this function print a arguments value to console, and return a that value.  
if an argument value has side effect, probably will do the unexpected behavior, because an argument value will be evaluated one times.  

	(print "hello")
	(print (print "hiho"))

<!-- > (print value) -->

<!-- print is a function that print a value was evaluated to console. -->
<!-- print is return a value of first argument. -->
<!-- so it useful preview the inputted value. -->
<!-- but, print is evaluated value. -->
<!-- so if a value has side effect then will not as your expected. -->

<!-- print関数はひとつの引数を取り、その入力を評価してconsole.logで表示する関数です。 -->
<!-- そして、実行後に返り値として入力された引数を返します。 -->
<!-- なので、出力だけでなく、値をトレースするのに便利です。 -->
<!-- しかし、print関数はほかの多くの関数と同様に、入力を一度評価するので、もし仮に入力が副作用を持つものであった場合には、あなたの意図しない動作をするかもしれません。 -->

<!--     << (print "hello!") -->
<!--     >> hello! -->
