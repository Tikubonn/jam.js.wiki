
# (list ...)

**list** is a function.  
it has variable length arguments.  
it create a list object by all argument values.  
it can mix the many types value, because it is use the object of javascript array.  

	(list 1 2 3)
	(list 
	  (list "name" "jam")
	  (list "age" 18))	

## access to element.

**nth**, **get** and some functions can access the it elements.  
if you accessed the undefined element, this function return the undefined value.  

	(setq lst (list 1 2 3))
	(nth 0 lst)
	(nth 4 lst)

## assignment to element.

function of **setf** can assign value to element, with using the function of getting.

	(setq lst (list 1 2 3))
	(setf (nth 0 lst) 4)
	
	
