## Overview / goals
In this part of the assignment, we'll get used to writing and testing Scala code in IntelliJ. The goals of this part are:
   + to practice writing Scala in IntelliJ
   + to practice reading, writing, and running tests for our code
   + to learn about `import`s

## Code structure
The code you'll be working on is in the `src` folder of your repository. The structure of this folder is important, so we should take a few moments to understand it:

  - `src` 
    - `main` the folder that contains our application files
      - `resources` a folder that contains non-code resources (for example, images) for our application
      - `scala` the folder that contains all the code for our application
        - `pioneer` a folder that contains code in the `pioneer` **package**. Packages are how we organize our code. We won't concentrate too much on packages, except to say that it's good programming practice to use them. For the most part, I'll give you the packages for assignments—you won't have to worry about making packages. However, if you're curious about packages, you can read more in [Scala's documentation](http://docs.scala-lang.org/tour/packages-and-imports.html).
          - `pictures` a package that contains our image-manipulation code. You'll be modifying this code in a later part of the assignment.
          - `practice` a package that contains the code you'll be modifying in this part of the assignment.
    - `test` the folder that contains files to test our application
      - `scala`
        - `pioneer` a folder that contains tests for the pioneer package
          - `practice` a folder that contains tests for this part of the assignment

## Implement and test the functions in the `pioneer.practice` package
Remember all the tests that failed when you ran them in the previous part of the assignment? Let's start making some of them work!

### `square`

In IntelliJ, open the file `src > main > scala > pioneer > practice > Practice.scala`. In that file, you'll notice that there is an incorrect definition of a function called `square`. Implement the function correctly. 

When you're done implementing `sqaure`, navigate to `src > test > scala > pioneer > practice > PracticeTests.scala`. This file contains the tests for the functions in `Practice.scala`. Right-click on the file name in the explorer on the left-hand side of IntelliJ. Select `Run 'PracticeTests'`. If your implementation of `square` is correct, then only 2 of the 9 tests should now be failing. 

_Now is a good time to commit and push to GitHub. Each time you finish a small piece of the assignment, you should commit and push, so that your work gets saved somewhere other than your computer._

### `repeat`
Implement the `repeat` function and re-run the tests. If `repeat` is implemented correctly, then all the tests should pass.

### `sleepIn`
In this part of the assignment, you'll write tests _and_ implement a function. 

We'll start by understanding the problem. Visit http://codingbat.com/prob/p187868 and read the description. 

Once you understand the problem, write an empty implementation in `Practice.scala`: something that always returns false. To declare the function, it might help to look up the name of some of Scala's [data types](https://www.tutorialspoint.com/scala/scala_data_types.htm).

Once you have an empty (and incorrect) implementation of `sleepIn`, write some tests in `PracticeTests.scala`. To write the tests, you can look at the other tests in the file and copy/paste/modify them to make new tests. You can also read the documentation for the testing library, which is called [ScalaTest](http://www.scalatest.org/). Make sure your tests cover all possible inputs and outputs to `sleepIn`.

After you've written tests, implement `sleepIn`. Then, re-run the tests! When implementing `sleepIn`, you might want to look at some of Scala's features such as [logical operators](https://www.tutorialspoint.com/scala/scala_logical_operators.htm).

## 

## Next steps
Next, we'll [[write a simple program|Create-a-program-that-uses-your-functions]] that uses the functions you just wrote.
