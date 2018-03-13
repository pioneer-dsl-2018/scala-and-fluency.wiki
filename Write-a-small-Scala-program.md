[Scastie]: https://scastie.scala-lang.org/

## [Scastie]

  1. Close the welcome message.
  1. Click the `New` button to create a new snippet.
  1. Click the `Worksheet` button to _disable_ the worksheet. The green dot should change to a black dot. _(More info: Disabling the worksheet lets us write full programs, rather than pieces of programs. In our assignments, we'll also be writing full programs, so this is the option we want.)

## Hello world
```scala
object Program extends App {
  println("Hello world!")
}
```

Run: Compiles and runs. Output below.

## Variables

```scala
object Program extends App {
  val name = "Ben"
  println("Hello, " + name + "!")
}
```

```scala
object Program extends App {
  val name: String = "Ben"
  println("Hello, " + name + "!")
}
```
_Type declaration_

```scala
object Program extends App {
  val name = "Ben"
  println("Hello, " + name + "!")
  
  name = "Benjamin"
  println("Hello, " + name + "!")
}
```

```scala
object Program extends App {
  var name = "Ben"
  println("Hello, " + name + "!")
  
  name = "Benjamin"
  println("Hello, " + name + "!")
}
```

But: functional programming

## Functions
```scala
  def printMessage(name: String): Unit = {
    println("Hello, " + name + "!")
  }
```
   + `def`
   + parameter types (required)
   + result type (plus good practice)
   + `Unit` is like `void`
   + `=` sign

```scala
object Program extends App {  
  def printMessage(name: String): Unit = {
    println("Hello, " + name + "!")
  }
  
  printMessage("Ben")
  printMessage("Benjamin")
}
```

## String interpolation
```scala
  def printMessage(name: String): Unit = {
    println(s"Hello, ${name}!")
  }
```

## Composing functions
```scala
  def greeting(name: String): String = {
    s"Hello, ${name}!"
  }
```

Note: no `return` statement. They function's result type is the type of the last expression in the function. 

```scala
  def greeting(name: String): String = s"Hello, ${name}!"
```

Note: Sometimes, you'll see declarations that don't declare a result type:

```scala
  def greeting(name: String) = s"Hello, ${name}!"
```
In some cases, Scala can infer the result type for functions, just like it can infer the types of values and variables. However, in this course, we'll almost always declare the result types of functions. Doing so makes it absolutely clear what the function does, to anyone reading the code.

```scala
  def display(message: String): Unit = println(message)
```

_Discussion about giving a different name to `println`_

```scala
object Program extends App {

  def greeting(name: String): String = s"Hello, ${name}!"
  
  def display(message: String): Unit = println(message)
    
  display(greeting("Ben"))
  display(greeting("Benjamin"))
}
```

```scala
  def yell(message: String): String = message.toUpperCase()
```

[String methods](https://www.scala-lang.org/api/current/scala/collection/immutable/StringOps.html)

```scala
  def yell(message: String): String = message.toUpperCase
```

[Best practices](https://docs.scala-lang.org/style/method-invocation.html#arity-0)

## Full program
```scala
object Program extends App {

  def greeting(name: String): String = s"Hello, ${name}!"
  
  def yell(message: String): String = message.toUpperCase
  
  def display(message: String): Unit = println(message)
    
  display(greeting("Ben"))
  display(yell(greeting("Benjamin")))
}
```




