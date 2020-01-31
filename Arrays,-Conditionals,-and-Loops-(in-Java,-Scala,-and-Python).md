# Arrays
* In Java
  * Arrays in Java are different than they are in other languages. Arrays in Java are actual objects that can be passed around and treated just like other objects.
  * To create an array in Java, use three steps:
    1. Declare a variable to hold the array
    2. Create a new array object and assign it to the array variable
       1. Using `new`, e.g. `String[] names = new String[10];`
       2. Directly initializing the contents of that array, e.g. `String[] chiles = {"jalapeno", "anaheim", "serrano", "habanero", "thai"}`
    3. Store things in that array
* In Scala
  * Array is a special kind of collection in Scala. On the one hand, Scala arrays correspond one-to-one to Java arrays. That is, a Scala array `Array[Int]` is represented as a Java `int[]`, an `Array[Double]` is represented as a java `double[]` and an `Array[String]` is represented as a Java `String[]`
* In Python
  * Python does not have built-in support for Arrays, but Python Lists can be used instead.
  * To create a list in Python:
    * use list(), or
    * []
## Built-in methods
* In Java
  * N/A
* In Scala
  * http://www.scala-lang.org/api/current/scala/Array.html
* In Python
  * append(): adds an element at the end of the list
  * clear(): removes all the elements from the list
  * copy(): returns a copy of the list
  * count(): returns the number of elements with the specified value
  * extend(): add the elements of a list (or any iterable), to the end of the current list
  * index(): returns the index of the first element with the specified value
  * insert(): adds an element at the specified position
  * pop(): removes the element at the specified position
  * remove(): removes the first item with the specified value
  * reverse(): reverses the order of the list
  * sort(): sorts the list

# Block Statements
* In Java, Scala, and Python:
  * A block statement is a group of other statements surrounded by braces ({}).

# If Conditionals
  * In Java
    * `if (boolean test) {`
      <br> &nbsp; `statement;`
      <br> `} else if (boolean test) {` 
      <br> &nbsp; `statement;`
      <br> `} else {`
      <br> &nbsp; `statement;`
      <br> `}`
  * In Scala
    * Scala only supports a single `if` and optional `else` block, and does not recognize the `else if` block as a single construct.
  * In Python
    * `if (boolean test) {`
      <br> &nbsp; `statement`
      <br> `} elif (boolean test) {` 
      <br> &nbsp; `statement`
      <br> `} else {`
      <br> &nbsp; `statement`
      <br> `}`

# The Conditional Operator
  * In Java
    * `test ? true_result : false_result`
  * In Scala
    * `val a = if (boolean test) true_result else false_result`
    * The ternary operator is just the normal Scala if/else syntax
  * In Python
    * Syntax: [on_true] if [expression] else [on_false]
    * Direct Method by using tuples, Dictionary and lambda, e.g., `a, b = 10, 20`
      * Use tuple for selecting an item
        * `print( (a, b) [a < b] )`
      * Use dictionary for selecting an item
        * `print( {True: a, False: b} [a < b] )`
      * Use lambda for selecting an item (more efficient than above two methods)
        * `print( (lambda: b, lambda: a) [a < b] )`
    * Ternary operator can be written as nested if-else
      * `"Both a and b are equal" if a == b else "a is greater than b" if a > b else "b is greater than a"`

# Switch Conditionals
|  | Java | Scala | Python |
|:-|:-----|:------|:-------|
|switch Conditionals| Syntax: Just like C <br> `<expression> match {` <br> `case <pattern match>:` <br> &nbsp; `<expression>` <br> &nbsp; `break;` <br> `[case...]` <br> `default:` <br> &nbsp; `<expression>` <br> }`  | Syntax: [Using a Match Expression](https://www.oreilly.com/library/view/learning-scala/9781449368814/ch03.html) <br> `<expression> match {` <br> `case <pattern match> => <expression>` <br> `[case...]` <br> `}` | N/A |
|for Loops| | | |
|while and do Loops| | | |
|do while Loops| | | |
|Breaking Out of Loops| | | |
|Labeled Loops| | | |