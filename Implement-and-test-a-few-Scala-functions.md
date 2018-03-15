## Overview / goals
In this part of the assignment, we'll get used to writing and testing Scala code in IntelliJ. The goals of this part are:
   + to practice writing Scala in IntelliJ
   + to practice reading, writing, and running ScalaTests
   + to learn about `import`s

## Code structure
The code you'll be working on is in the `src` folder of your repository. The structure of this folder is important, so we should take a few moments to understand it:

  - `src` the folder that contains all the files for our application
    - `main` the folder that contains our application files
      - `resources` a folder that contains non-code resources (for example, images) for our application
      - `scala` the folder that contains all the code for our application
        - `pioneer` a folder that contains code in the `pioneer` **package**. Packages are how we organize our code. We won't concentrate too much on packages, except to say that it's good programming practice to use them. For the most part, I'll give you the package structure—you won't have to worry about it. However, if you're curious about packages, you can read more in [Scala's documentation](http://docs.scala-lang.org/tour/packages-and-imports.html).
          - `pictures` a package that contains our image-manipulation code. You'll be modifying this code in a later part of the assignment.
          - `practice` a package that contains the code we'll be modifying in this part of the assignment.
    - `test` the folder that contains files to test our application
      - `scala` the folder that contains all the code for our application
        - `pioneer` a folder that contains tests for the pioneer package
          - `practice` a folder that contains tests for this part of the assignment

1. Run tests
1. Implement `square`
1. Implement `repeat`
1. `sleepIn`
   - tests
   - implementation
