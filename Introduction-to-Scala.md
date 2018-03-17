[Scastie]: https://scastie.scala-lang.org/

## Overview
In this part of the assignment, you'll start to familiarize yourself with Scala. We'll learn:
  - what a program looks like 
  - how to define and use values and variables
  - how to define and call functions
  - some recommended practices for programming in Scala
  - some justifications for why Scala looks and behaves the way it does

There's nothing to turn in for this part of the assignment, but what we learn here is necessary for the rest of the assignment.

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

This code creates a **value** called `name` and initializes it with `"Ben"`, which is a `String`. 

### For Java programmers 
Python programmers, you can ignore this next part about types :). 

Java programmers, notice that we don't need to declare the type of `name`. Scala will **infer** it (in other words: Scala will automatically figure it out). 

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
In Scala, our default will be to use a `val` instead of a `var`. Doing so makes it easier to reason about and understand our (and other people's) programs. When we use something like `val x = 3` in a block of code, then we know that `x` always refers to `3` in that block of code. When we see `x` in a block of code and we want to know where its value came from, we only have to scan up in the block of code to look for one thing: `val x = …`. If `x` were a `var`, then we'd have to look for `var x = …` _and_ any cases of `x = …`. 

You might find it strange at first to think of "variables" that can't be reassigned a new value. But we'll get used to it over time. A key tool to programming in this way is the function: if we want to print different messages with different names, we'll write a function that takes the name as an argument. Let's do that now.

## Functions
Here's the definition of a function that takes `name` as an argument and prints a greeting to the screen:
```scala
  def printMessage(name: String): Unit = {
    println("Hello, " + name + "!")
  }
```

Let's take this function definition piece-by-piece. 

The **`def`** begins a function definition, and it is followed by the name of the function, which is `printMessage`. 

The **parameters** come after the function name. Our `printMessage` function has one parameter: `name`, whose type is `String`. In Scala, we _must_ declare the type of each parameter. If we had left off the type declaration `: String`, we'd get an error.

After the function name and parameters comes the function's **result type**: the type of value that the function returns. In Scala, we will always declare a function's result type. Our `printMessage` function's result type is `Unit`, which is like `void` in Java. It means that the function won't give back a value to be used, but instead is called for its **side-effect**: printing a message to the screen. 

After the function's result type, we write `=`, followed by the **function's body**: the code block for the function, including the curly braces.

Here's what a full program looks like, which declares and calls the `printMessage` function. Type it into Scastie and run it:

```scala
object Program extends App {  
  def printMessage(name: String): Unit = {
    println("Hello, " + name + "!")
  }
  
  printMessage("Ben")
  printMessage("Benjamin")
}
```

This program has the same output as the previous program we wrote, but we didn't need to use a `var`. Instead, we wrote a function that takes the name as an argument and can be called multiple times with different arguments. 

Now we know how to write a program and how to define and call functions. That's most of what we need to know to do this week's work! The rest of this page contains some information about a few more helpful Scala features.

## String interpolation

**String interpolation** lets us define strings that have placeholders for values. Using string interpolation, we can replace this string:
```
"Hello, " + name + "!"
```
with this string:
```
s"Hello, ${name}!"
```
Notice the `s` at the beginning of the string, which tells Scala that the string should be interpolated. The interpolated string lets us refer to `name` inside the string. Scala will replace `${name}` with the value of `name`. 

Use string interpolation to redefine the `printMessage` function like so:
```scala
  def printMessage(name: String): Unit = {
    println(s"Hello, ${name}!")
  }
```

## Composing functions
Let's define another function, called `greeting`:
```scala
  def greeting(name: String): String = {
    s"Hello, ${name}!"
  }
```
This function takes one parameter, a `String` called `name`, and its result type is a `String`. Notice that **there is no `return` statement in our function.** Scala functions don't generally use `return`. Instead, the function returns the result of the last thing in the function. In the `greeting` function, there is only one thing in the function: an interpolated string. 

When a function's body has only one line, we can omit the curly braces, like so:
```scala
  def greeting(name: String): String = s"Hello, ${name}!"
```

If you read other Scala code, you'll sometimes see that function definitions omit the result type:
```scala
  def greeting(name: String) = s"Hello, ${name}!"
```

Technically, Scala functions can _sometimes_ omit the result type; however, _we_ will always choose to declare it. We do so for two reasons:
   1. Declaring a function's result type makes it easier for us and other people to read and understand the code. If we omit the result type, then a reader of the code must examine the rest of the function to figure out what kind of value is returned by the function. If we specify the result type, then the reader only has to look at the function declaration.
   2. Sometimes, Scala _requires_ us to declare a function's result type. To understand when and why we're required to declare the result type, we have to understand a little bit about how Scala infers types, which isn't the focus of this course. 

Let's define another function:
```scala
  def display(message: String): Unit = println(message)
```
Notice that this definition is essentially just a way for us to provide another name for `println`. It might seem strange to do so at first, but there can be a good reason for renaming `println`. In DSLs, names matter, and we want our DSL to define names that make sense to the users of our language and makes it easier for the users to read and write programs in the DSL. For example, compare the following two lines of code:
```
println(greeting("Ben"))
display(greeting("Ben"))
```
Both lines compose two functions. But the second line is probably more readable, especially to programmers who aren't familiar with other programming languages that have `println` (such as Java).

#### Calling `String` methods

Scala's `String`s (like strings in most programming languages) have 
[methods](https://www.scala-lang.org/api/current/scala/collection/immutable/StringOps.html)
that let us perform interesting operations on strings. Here's an example:
```
"Hello".toUpperCase()
```
This expression calls the `toUpperCase` method on `"Hello"`, which yields `"HELLO"`. 

Scala also lets us call the method _without_ the parentheses, like so:
```
"Hello".toUpperCase
```
It's considered [good Scala style](https://docs.scala-lang.org/style/method-invocation.html#arity-0)
to omit the parenthesis from a method call, whenever that method has no side effects (such as printing to the screen). 

Let's use the `toUpperCase` method to define one more function:
```scala
  def yell(message: String): String = message.toUpperCase
```

## Full program
Now, lets put all the function definitions together into a program:
```scala
object Program extends App {
  def greeting(name: String): String = s"Hello, ${name}!"
  
  def yell(message: String): String = message.toUpperCase
  
  def display(message: String): Unit = println(message)
    
  display(greeting("Ben"))
  display(yell(greeting("Benjamin")))
  display(greeting(yell("Benji")))
}
```
Notice how the `greeting` and `yell` functions both take and result in a `String`, which make them composable. The composition, combined with the readable function names create a very small, fluent library!

## Summary
Here are some of the important things we learned about Scala from this part of the assignment:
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
  - We _must_ declare the types of a function's parameters.
  - Scala functions don't generally have `return` statements. Instead, a function returns the last thing in the function's body, and the function's result type is the type of that expression.
  - We will prefer to always declare a function's result type, because it makes it easier to understand the code.
  - The `Unit` type is like `void` in Java.
  - The syntax for string interpolation looks like this: `s"Hello ${name}"`.
  - When a method takes no arguments _and_ it has no side effects, we should call it without parentheses, like so: `message.toUpperCase`.

## Next steps
In the next step of the assignment, you'll [[install Scala on your computer|Install-Scala-on-your-computer]], so you can do some more serious Scala programming!