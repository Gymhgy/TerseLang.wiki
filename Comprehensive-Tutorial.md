1: Overview
====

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

2: Expressions
====
The most basic unit in Terse is an expression.

Expressions are composed of a “starting value”, followed by a chain of function invocations. For example, the program:

````
哦太着3)该
````
Consists of a starting value `哦`, then followed by a chain of function invocations: `太`, `着` (with 3 as argument), `该`. The program computes `3|x|-1`

Starting values are either strings, numbers, variables, or if not present, Terse makes a guess on what the starting value is. That will be explained further in the section on Autofills/Implicit Input.

Function calls are right associative, so the following program:

````
1点1点1点1
````

Can be interpreted like this C-style pseudocode:

````
1.点(1.点(1.点(1)))
````

To denote where arguments end and a second function invocation begins, brackets can be used:

````
1点1)点1点1
````

````
1.点(1).点(1.点(1))
````

However, as we’ll see later, functions come in several “tiers”, which takes away the need for brackets in most cases.

2.1: Program Structure
----
A program in Terse is a sequence of expressions:

````
[expression 1][expression 2][expression 3] etc.
````

The last expression is executed, and its value is outputted. All expressions can also be interpreted as function definitions, which can later be referenced with special functions. This opens all sorts of possibilities, such as recursion. Further details in Section 4.8: Referring to Previously Defined Expressions.

3: Literals & Variables
====


String literals start and end with `"`. For example, `"Hello, World!"` evaluates to `“Hello, World!”` A string list literal also starts and ends with ", but the contents in between are separated by `‘`. For example, `"Fizz‘Buzz"` evaluates to `["Fizz", "Buzz"]`.

Number literals are in base-10 decimal and self-explanatory – `2.5` → 2.5, `1` → 1.0, `0` → 0, etc. Negative numbers are created by first writing out a positive number and applying the function `因` to it – `2.5因` → -2.5
There exists 19 builtin variables:

Variable | Value | Variable | Value
-- | -- | -- | --
哦 | 1st input | 孩 | 10
情 | 2nd input | 斯 | 16 - also 1st parameter variable
作 | 3rd input | 成 | 15 - also 2nd parameter variable
跟 | 4th input | 它 | 14 - also 3rd parameter variable
面 | Input array | 感 | 13 - also 4th parameter variable
爱 | Assignable variable/autofill | 干 | 12 - also 5th parameter variable
已 | " " (Space) | 法 | 11 - also 6th parameter variable
之 | "\n" (Linefeed) | 电 | 100
问 | "" Empty String | 间 | 1000
错 | -1 |   |  

Variables evaluate to their value.

3.1: Lists
----

Aside from Numbers and Strings, the third datatype in Terse is the List. There are no list literals, but the string list literals in the previous section can be used to create a list.

Another method to create a list is through the `走` (pair) function, which takes two inputs `a`, `b` and returns `[a, b]`.

Lists are 1-indexed. The function `定` is used to index into lists.

4: Functions
====

There are two types of functions: Unary and Binary.

4.1: Unary Functions
----

Unary functions take no arguments besides the caller. For example, the program

````
哦太
````

Is akin to:

````
哦.AbsoluteValue()
````

4.2 Binary Functions
----
Binary functions have a caller, as well as an argument. Both the caller and arguments are expressions.

````
哦着3
````

Is akin to

````
哦.Multiply(3)
````

4.3: Higher Order Functions
----
Some functions take in other functions as their argument. These are known as higher-order functions. An expression passed into a higher-order function is not evaluated immediately, instead cached as a function that the higher-order function can do as it pleases with.

Let’s look at one of the most commonly used higher-order functions, `让`, which applies `f` over each element of its input list.

For example, running `让着3` on the input `[1, 2, 3, 4, 5]` will run `着3` (multiply by 3) over each element, resulting in `[3, 6, 9, 12, 15]`

There are 6 “parameter variables” (`斯成它感干法`) to be used in higher order functions. The argument function will itself take in a certain amount of parameters. For example, `让`’s argument function will take 2 parameters: the element being mapped and the index of that element.

The 6 parameter variables are put in a stack, and as a higher-order function is invoked, parameters are popped. When the higher-order function ends, those parameter variables are once again returned to the stack.

Here is an example: say given an integer `n`, display all primes less than or equal to `n`, but double the primes at the end. We will do this with the help of the higher-order functions `啊` (filter) and `意` (count), and `让` (map).

````
哦啊斯意斯下成}现2}让斯经
哦啊　　　　　 　 }　　Filter; From 1..n, keep all i that satisfy predicate
　　　　　　　 　  　　Pop parameter variable 斯
　　斯意　　　}　  　　　Count; how many numbers from 1..i satisfy predicate
　　　　　　　 　  　　　Pop parameter variable 成
　　　　斯下成 　  　　　　Is n divisible by i? Count it if it does
　　　　　　　 　  　　　Push parameter variable 成 back
　　　　　　　 现2 　　　Is the count equal to 2? Keep it if it does

We have our primes under n, now we have to double them
让　　　　　 　  　　Map; for each prime
　斯经　　　　 　  　　Double it
````

You can see how parameter variables get popped and pushed when higher-order functions start and end.

4.4: Conditionals
----
Conditionals are done via 2 higher-order functions:

Function | Type | Description
-- | -- | --
[caller]开[function] | Binary (higher-order function) | If the caller is truthy, return the caller. Else, execute and return the result of the argument function.Analogous to short-circuiting Logical OR (II) in JavaScript.
[caller]把[function] | Binary (higher-order function) | If the caller is falsy, return the caller. Else, execute and return the result of the argument function.Analogous to short-circuiting Logical AND (&&) in JavaScript.

4.5: Autofills/Implicit input
----

Many times, you will not need to explicitly specify what arguments you pass into a function or what is calling a function. Terse will try to automatically substitute what it thinks is the appropriate value.

There are two autofills at any given time. At the start, the first autofill will be the first input and the second input. If there is no second input, set the second autofill to the first input as well.

Inside the argument of a higher order function, the autofills are replaced with the current popped parameter variables.

Now we have our two autofills, we apply them as follows
1. If the autofill is the sole argument to a higher order function, use the higher order functions "default function" as the argument, which is usually (but not always) the identity function.
2. If the autofill is the sole argument to a binary function, apply the second autofill.
3. Else apply the first autofill.
This simple procedure is surprisingly powerful.

Let’s go through a simple example in the case where only one input is given. The following program outputs 1 if the input is a palindrome, and 0 if not:

````
现女
````

`现` tests for equality, while `女` is the reverse function. This is parsed as

````
Autofill.Equals(Autofill.Reverse())
````

Since we only have one input in this case (a string to be tested), that input is substituted in and we get

````
哦现哦女
````

Which is akin to

````
Input1.Equals(Input1.Reverse())
````

Now let’s try a task with more inputs. Let’s evaluate `也)着真}妈` (‘`}`’ is equivalent to ‘`))`’), which is parsed as:

````
Autofill.Add(Autofill).Divide(Autofill.Multiply(Autofill)).Halve()
````

Recall our second rule: if the autofill is the sole argument to a binary function, replace it with the second autofill, which would be the second input.

````
Autofill.Add(Autofill).Divide(Autofill.Multiply(Autofill)).Halve()
             ^^^^^^^^                           ^^^^^^^^
````

````
Autofill.Add(Input2).Divide(Autofill.Multiply(Input2)).Halve()
````
All other autofills are replaced with the first autofill, which would be the first input.

Thus, 也)着真}妈 computes `(a+b) / (a*b) / 2`

4.6: Function Tiers
----
Each binary function has 4 representations, called tiers. For example, the function 让 (Map) has the following forms: `o` (tier 0), `O` (tier 1), `就` (tier 2), and `让` (base form).

Tiers eliminate the need for brackets in most cases. To see how, let’s use the previous program: `也)着真}妈`. To denote when the first function call ends and the second starts, we had to insert brackets.

First, let’s define the “length” of an expression. Recall that an expression is composed of a starting value, and then a chain of function invocations. The length will be the number of function invocations, plus one if the starting value was not an autofill.

`然" ")见经` → `Autofill.Split(" ").Take(Autofill.Double())` → length 2 
(2 function calls, split and take)
`妈` → `Autofill.Halve()` → length 1 (1 function call)
`情如3` → `情.Subtract(3)` → length 2

Now let’s return to the concept of a tier. Tier one functions cut off expressions past length 1, tier two functions cut off expressions past length 2. Tier zero functions cut off expressions at length 0, effectively only using autofills for its argument. Base form functions have no restrictions.

Let’s illustrate this with the function `样` (Absolute Difference), whose tiers are `A` (tier 0), `a` (tier 1), and `不` (tier 2). `妈` is just an unary function (halve).

Tier | Program | Pseudocode
-- | -- | --
Tier 0 | 情A妈妈妈 | 情.样(Autofill).妈().妈().妈()
Tier 1 | 情a妈妈妈 | 情.样(Autofill.妈()).妈().妈()
Tier 2 | 情不妈妈妈 | 情.样(Autofill.妈().妈()).妈()
Base form | 情样妈妈妈 | 情.样(Autofill.妈().妈().妈())

Going back to the example program from the previous section, `也)着真}妈` can also be rewritten. We can replace `也` with its tier zero form `B`, `着` with its tier one form `e`, and `真` with its tier zero form `U`, and completely remove the need for brackets:

````
BeU妈
Autofill.Add(Autofill).Divide(Autofill.Multiply(Autofill)).Halve()
````

Let’s try a more complicated example.Going back to the FizzBuzz program, here is a nice colorful diagram:

![image](https://user-images.githubusercontent.com/49801033/202554889-7fb78cf0-e881-49b8-8eff-b592b910e82a.png)

The tier unlimited `让` has to be terminated by a bracket . 
The tier one functions `我` and `u` both have a length 1 expression as their argument, 5 and `"Fizz'Buzz"` respectively.
The tier two function `一` has an expression of length 2 as its argument: `3我5`
The tier zero function `开` has nothing after it; a length 0 expression.

4.7: Vectorization
----
An important concept in many array languages and golfing languages is vectorization. In a typical language, addition of two arrays `[1,2,3,4,5]` and `[3,4,5,6,7]` will result in an error. However, it does make sense to add each corresponding pair of elements. Let’s use the function `也`, addition. 

`2也2` evaluates to 4, as expected.

Things get interesting if either the caller or the argument or both are lists. Suppose we pass `[1,2,3,4,5]` as the first input and 2 as the second:

````
也
Inputs: [1,2,3,4,5], 2
Output: [3,4,5,6,7]
````

Similarly, if the list is the second input:

````
也
Inputs: 2, [1,2,3,4,5]
Output: [3,4,5,6,7]
````

Now if both inputs are lists:

````
也
Inputs: [1,2,3,4,5], [2,4,6,8,10]
Output: [3,6,9,12,15]
````

Functions that vectorize will be noted in the documentation.

4.8: Referring to Previously Defined Expressions
----
Recall a Terse program is of the form

````
[expression 1][expression 2][expression 3][expression 4]...
````

One important term here is “previous expression:” If we are currently executing expression n, “previous expression” refers to expression n-1. This wraps, so referring to the “previous expression” while in expression 1 will execute the last expression.

Terse has several functions for referring to previously defined expressions:

Function | Type | Description
[caller]明 | Unary | Execute the previous expression with the caller as the input.
[caller]，样[number] | Binary | Execute the nth expression, with the caller as input
[caller]，也[arg] | Binary | Execute the previous expression with caller and arg as input
[caller]，和[predicate] | Binary (higher-order function) | While the predicate is satisfied, repeatedly execute the previous expression with caller as initial input
[caller]，下[number] | Binary | Execute the previous expression a specified amount of times, collecting intermediate results.

5: Sample Programs
====
Here are a few sample problems in Terse, with walkthrough explanations

5.1: Hex Codes
----
Task: Given RGB values from 0 to 255, convert it to a hex format.

Input: An array of 3 values [R, G, B], e.g. [221, 254, 98]
Output: A hex code in the format #rrggbb, e.g. #DDFE62

````
'#儿m斯死
````

[Try it here](https://gymhgy.github.io/TerseLang/?code=4xueONjE&in=WzIyMSwgMjU0LCA5OF0)

````
'#儿 　　　　　　"#" + 
  　m斯　　　　　　Input to base 16 (vectorizes)
  　 　死　　　　　Join ["DD", "FE", "62"] -> "DDFE62"
````

5.2: Rule 110
----
Task: Simulate Rule 110.

Input: 	A starting configuration, e.g. "1001000100100000110110110110111010111011"
	The number of iterations, e.g. 40
Output: The ending configuration

````
0^^0{3让打子220打)死哦，D而觉'0 死
````

[Try it here](https://gymhgy.github.io/TerseLang/?code=5kZG5knplLaB6OjmtvHEzf8Dw6_l5vbE&in=IjAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxIg&in=MzA)

Example Input/Output:

````
"000000000000000000000001"
20
                       1
                      11
                     1 1
                    1111
                   1   1
                  111 11
                 1  11 1
                1111 111
               1   11  1
              111 1 1111
             1  1111   1
            1111   11 11
           1   11 1 11 1
          111 1 1111 111
         1  1111   11  1
        1111   11 1 1111
       1   11 1 1111   1
      111 1 1111   11 11
     1  1111   11 1 11 1
    1111   11 1 1111 111
````

````
0^^0{3让打子220打)死　　 　　　Expression 1
      　　　   　 　哦，D　　　Expression 2

0^^0  　　　   　 　　　 　　　Append/Prepend 0 (0+s+0)
    {3让　　   　)　　　 　　　For each len 3 subsection e.g. ["110", "100"]
      　打　   　 　　　 　　　　From binary ("010" → 2)
      　　子220打 　　　 　　　　Index into "11011100" (220 in binary)
      　　　   　 　　　 　　　　(Remember Terse is 1-indexed!)
      　　　   　 　　　 　　　The above is our "next-state" function.
      　　　   　 　哦，D　　　Execute the prev. expression repeatedly,
      　　　   　 　　　 　　　　collecting intermediate results.
而觉’0 死      　 　　　 　　　Pretty printing - Join list w/ newlines,
　　   　      　 　　　 　　　　replace "0" with " "
````

5.3: Enumerating the Rational Numbers
----
Task: Print the first n positive rational numbers, in any order, as long as they are all unique.

Input: n
Output: First n rationals, e.g. ["1/1", "1/2", "2/1", "1/3", "3/2", "2/3", "3/1", "1/4", "4/3", "3/5"]

````
0k2Y打#哦让该明^'/^明
````
Try it here: https://gymhgy.github.io/TerseLang/?code=5jboGLYbzZSxykbjJEbK&in=Nw 

Alternative program (same length)

````
用用话0k2Y打#){2是'/
````
Try it here: https://gymhgy.github.io/TerseLang/?code=tbWj5jboGLYb8UnoVuMk&in=Nw

Both answers utilize the Stern-Brocot sequence, with the property that “a(n)/a(n+1) runs through all the reduced nonnegative rationals exactly once”

I use the observation that “a(n+1) is the number of ways of writing n as a sum of powers of 2, each power being used at most twice (the number of hyperbinary representations of n).”

Note: as a result, these implementations are very very slow once you get past n > 9, as the complexity of both algorithms is O(3^n).

Source: https://oeis.org/A002487

Explanations:
````
0k2Y打#哦让该明^'/^明
0k2Y打#　　　　    　　　Helper expression - calculates a(n+1)
0k2 　 　　　　    　　　[0, 1, 2]
   Y　 　　　　    　　　nth Cartesian power
    打 　　　　    　　　Convert from binary (or hyperbinary)
    　#　　　　    　　　Count occurrences of n
哦让该明^'/^明     　　　Main expression - input: n
哦让　　    　     　　　For each k in [1..n]
　　该明    　     　　　　a(k)
　　　　    明     　　　　a(k+1)
　　　　^'/^     　　　　　Join with '/'
````

````
用用话0k2Y打#){2是'/　　Main expression - input: n
用用　    　    　  　　n + 2
　　话    　 )　　　　　For each k in [0..n+2)
　　　0k2Y打# 　　　　　　Calculate a(k+1) (see above)
　　　    　  {2　　　　Take subsections of len 2 (overlapping pairs)
　　　    　    是'/　　Join each pair with '/'
````

6: Next Steps
====
1. String compression. Most golfing languages have some form of string compression, which Terse currently lacks.
2. Extend the number of functions. There are still a good number of characters that are not mapped to any function.
3. Fix bugs, whenever they occur.

7: Acknowledgements
====
Terse was inspired by the existing golfing languages of Japt and Jelly. I owe special thanks to Japt, as that was my first intro to golfing languages. The “tier” concept arose as a result of trying to fix flaws I saw in Japt that made it unnecessarily verbose.

Additionally, the online Terse interpreter was heavily inspired by Peter Noble’s online Japt interpreter.