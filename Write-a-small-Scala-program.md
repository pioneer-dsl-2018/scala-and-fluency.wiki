[Scastie]: https://scastie.scala-lang.org/

## Overview
In this part of the assignment, you'll start to familiarize yourself with Scala. We'll learn:
  - what a program looks like 
  - how to define and use values and variables
  - how to define and call functions
  - some recommended practices for programming in Scala

We'll be using [Scastie], an online version of Scala. Here's how to get set up in Scastie:
  1. Go to https://scastie.scala-lang.org/. Close the welcome message, if it's displayed.
  1. Click the `New` button to create a new snippet.
  1. Make sure we're _not_ in Worksheet Mode: The dot next to the `Worksheet` button should be black. If it's green, click the `Worksheet` button, which should turn the dot black and disable worksheet mode. _(Disabling worksheet mode lets us write full programs, rather than pieces of programs. In our assignments, we'll also be writing full programs, so this is the option we want.)_

## Hello World

Let's write our first program in Scala! 

In the Scastie editor, type the following code:
```scala
object Program extends App {
  println("Hello world!")
}
```

Click the `Run` button. Scastie will compile and run your program, and the results will be displayed in the Console (the box at the bottom of the screen):
![Running HelloWorld on Scastie](https://user-images.githubusercontent.com/2831333/37379370-76522bc4-26f0-11e8-846e-021d36fcbce7.png)

Let's talk about the program...

This code indicates that we're writing a program in Scala:
```scala
object Program extends App {
  …
}
```

All of the code for our main program in Scala goes between the curly braces. 

This code is similar to the following Java code:
```java
public class Program {
  public static void main(String args[]) {
     …
  }
}
```

Later in the course, we will explore what an `object` is (spoilers: it's similar to a class) and what `extends` does (spoilers: it has to do with inheritance / subclassing). For now, we'll be content to know that `object Program extends App` lets us create a Scala program.

The body of our program contains one line of code:
```scala
  println("Hello world!")
```
This code prints the string `Hello world!` to the screen. 

Notice that there is no semicolon at the end of the line of code. Unlike Java, we don't need to use semicolons in Scala code.


## Values and variables
In Scastie, modify your program so that it looks like this (you can use your own name 😃):
```scala
object Program extends App {
  val name = "Ben"
  println("Hello, " + name + "!")
}
```

This code creates a **value** called `name`, initializing it with `"Ben"`, which is a `String`. Notice that, unlike in Java, we don't need to declare the type of `name`. Scala will **infer** it (in other words: Scala will automatically figure it out). 

If we _want_ to declare the type, we can do so like this:
```scala
  val name: String = "Ben"
```
Most of the time, however, we will let Scala figure out the types of `val`s.

### `val`s cannot be reassigned
In Scastie, change your code so that it looks like this, then run the code:
```scala
object Program extends App {
  val name = "Ben"
  println("Hello, " + name + "!")
  
  name = "Benjamin"
  println("Hello, " + name + "!")
}
```
You should get an error that says `reassignment to val`. That's because it's illegal in Scala to assign a new result to a `val`. Once we initialize a `val`, we cannot set it to a new value. 

If we need a name whose value can change, we should use `var`...

### `var`s can be reassigned
In your Scastie program, change `val` to `var`, so the code looks like this:
```scala
object Program extends App {
  var name = "Ben"
  println("Hello, " + name + "!")
  
  name = "Benjamin"
  println("Hello, " + name + "!")
}
```
If you run this code, you'll see that the program compiles and prints two messages to the screen. Unlike `val`s, `var`s can be reassigned: they're like the regular variables that you're familiar with from other programming languages.

### It's a good idea to use `val` instead of `var`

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

## Summary
  - To create a Scala program, we write 
    ```
    object Program extends App {
      …
    }
    ```
    and put the program's code between the curly braces.
  - We don't need to put a semicolon at the end of a line of Scala code.
  - We cannot reassign to a `val`. We can reassign to a `var`.
  - We will prefer `val`s over `var`s because that makes it easier to reason about and understand our programs. We'll use a `var` only when something really needs to change over time.
  - We won't usually declare the types of `val`s or `var`s because Scala can infer them.

