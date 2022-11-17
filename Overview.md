Overview
-----

Terse is a golfing language, where readability is thrown out the window in favor of writing the shortest programs possible.
An interpreter can be found online at: https://gymhgy.github.io/TerseLang/ 

Here is an example:

````
电让一3我5u"Fizz‘Buzz"死开】而
电　　 　             　　　　　　100
　让　 　             　　】　　　Map i from [1..100] to
　　一3我5            　　　　　　　Is i divisible by [3,5] (vectorizes)?
　　　 　             　　　　　　　Yield [0,0] if divis. by none, [1,0]
　　　 　         　　　　　　　　　if divis. by 3 only, [0,1] if divis.
　　　 　           　　　　　　　　by 5 only, and [1,1] if divis. by both
　　　 　 u"Fizz‘Buzz"　　　　　　　Mask onto ["Fizz", "Buzz"]
　　　 　             死　　　　　　Join (["Fizz", "Buzz"] -> "FizzBuzz")
　　　 　             　开　　　　　OR - replace empty string with i
　　　 　             　　　而　　Join w/ linefeeds
````
Try it here: https://gymhgy.github.io/TerseLang/?code=3pRb6VTrQOIFNEVF5AFARUXixJP0ww 

Notable features:

1. Large number of built-in functions to save bytes

2. Function composition

3. Tacit arguments

4. Function tier system
