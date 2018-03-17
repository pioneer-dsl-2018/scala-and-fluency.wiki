## Overview
In this part of the assignment, you'll write a small program that uses one or more of the functions you wrote in the previous part of the assignment.

The goal of this part of the assignment is to learn about Scala's support for **modularity**: The ability to separate code into different pieces that can be reused across programs.

## Write a new program
Let's write a program that uses the functions you wrote in the previous part of the assignment.

In IntelliJ, right-click on the `src` > `main` > `scala` > `practice` folder and select `New` > `File`. For the filename, use `PracticeProgram.scala`. _(IntelliJ may ask if you want to add the file to Git. Select yes. If IntelliJ doesn't ask you to add the file, then you should add it manually with Sourcetree or whichever git program you use.)_

For the contents of the file, write a basic program called `PracticeProgram`. Something like this:
```scala
package pioneer.practice

object PracticeProgram extends App {
  println("hello")
}
```

The first line declares the program to be in the `pioneer.practice` package (the same package as the code you wrote in the previous part). The rest of the program should look familiar to you.

Run the program, just to make sure it works.

## Call your `square` function from your program

Change the body of your program to the following:
```scala
  val result = square(2)
  println(s"The square of 2 is ${result}.")
```

If you run the program, you should get an error that says `not found: value square`, and IntelliJ should indicate in your code that there is an error. That's because Scala doesn't know about the `square` function. If we want to use it, we need to `import` it, like so:

```scala
package pioneer.practice

import Practice.square

object PracticeProgram extends App {
  val result = square(2)
  println(s"The square of 2 is ${result}.")
}
```

The line `import Practice.square` tells Scala to look for the `square` function in the `Practice` object. After the `import`, we're free to use `square` in the program. If you run the program now, it will succeed.

Scala's `import` feature is powerful and useful. (If you're familiar with `import`s in Python, Scala's is similar; and it's a bit more powerful than `import`s in Java.) Check out some [examples](http://docs.scala-lang.org/tour/packages-and-imports.html#imports) of this feature for yourself. Play around with importing different functions from the `Practice` object and calling them in your program.

## A more general program

Let's make the program a bit more general: it will ask the user of the program to enter a number, then print the square of that number:
```scala
package pioneer.practice

import Practice.square

object PracticeProgram extends App {
  print("Enter a number: ")
  val inputNumber = scala.io.StdIn.readInt()
  val result = square(inputNumber)
  println(s"The square of ${inputNumber} is ${result}.")
}
```

When you run this program, you can enter a number by clicking in the Console at the bottom of IntelliJ, typing in a number, and pressing `Return`.

Congratulations! You've written an interactive program that uses some code that you've written and tested!

## Next steps
In the next part of the assignment, we'll [[modify the Picture library | Add-fluency-to-the-Picture-library]] to make it more fluent.