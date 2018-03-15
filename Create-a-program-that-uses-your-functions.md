Right-click on `practice` folder and select `New File`. For the filename, use `PracticeProgram.scala`. 

_IntelliJ may ask if you want to add the file to Git. Select yes. If IntelliJ doesn't ask you to add the file, then you can add it with Sourcetree._

```scala
package pioneer.practice

object PracticeProgram extends App {
  println("hello")
}

```

Run the program

```scala
  println(s"The square of 2 is ${square(2)}.")
```

Error

```scala
package pioneer.practice

import Practice.square

object PracticeProgram extends App {
  println(s"The square of 2 is ${square(2)}.")
}
```

Talk about import: import the `square` function from the `Practice` object.

http://docs.scala-lang.org/tour/packages-and-imports.html#imports

Play around

```scala
package pioneer.practice

import Practice.square

object PracticeProgram extends App {
  print("Enter a number: ")
  val inputNumber = scala.io.StdIn.readInt()
  println(s"The square of ${inputNumber} is ${square(inputNumber)}.")
}
```

To enter a number, click in the Console at the bottom of IntelliJ, type in a number, and press `Return`.

Play around, submit something interesting.