
# (syntax arguments body...)

syntax is a function.   
it making special function and return it, but that is pure javascript function same as other functions.   

that difference is a evaluate of arguments.   
other parts is same as lambda.  

if made function called, that will run body with unevaluated arguments.  
unevaluated value is keeping the unevaluated formula.   
and you can control the timing of evaluate.  
that is usefull, in the case that some formula that are do not want evaluate yet.  

## how evaluate the value?

you could use the function of force.  
it return a evaluated argument.  

## example

this example is making if.  

	(setq if2 
	  (syntax (lisy condition then else)
	    (if (force condition) then else)))
		
	(if2 true true false)

## how to evaluate a  value?

you could use the function of force. it will return a evaluated argument.  
