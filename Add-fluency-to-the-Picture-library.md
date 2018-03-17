[Pulls]: https://github.com/pioneer-dsl-2018/scala-and-fluency/pulls

## Overview
In this part of the assignment, we'll modify the `Picture` library, to make it more fluent. In particular, we want to make it easier for users of this library to compose multiple operations on pictures, without needing to load and save a new picture each time.

## Add fluency to the `Picture` library
In the `pioneer.pictures` package, modify the functions in `Picture.scala` so that the operations are easier to compose. Also, modify `PictureProgram.scala` so that it uses the new functions correctly. 

Here are a few comments / hints:
  - In your program, if you want to use the picture that comes with the code, call:
    ```scala
    resource("/image.png")
    ```
    which will give the location of that picture on your hard drive.
  - Feel free to change the names of the operations, if you feel like they aren't clear or consistent.
  - To follow the design we talked about in class, most of the operations should take one argument whose type is `BufferedImage` and return a value whose type is `BufferedImage`.
  - You probably won't need to change much inside each function. In particular, you shouldn't need to change the parts of the function that perform the pixel-by-pixel operations.
  - Remember that a Scala function returns the result of the last statement in the function's body.
  - Don't commit any new images to your repository. 

## Reflection questions
Once you've finished your changes, answer the question in the `reflection.md` file, which came with your repository.

## Next steps
You've finished with this part of the assignment. Remember to **[submit a pull request][Pulls]** and [[peer-review and answer discussion questions|Peer-review-and-discussion-questions]].

## Exploring further
If you feel like exploring some more, here are some ideas. These things are completely optional (and not worth points); but they give you jumping-off points if you're interested in going a little deeper into the assignment:
   - Implement another operation in the `Picture` library. You might take a look at the algorithms described [here](https://www.cs.umb.edu/~jreyes/csit114-fall-2007/project4/filters.html). [Solarize](https://www.cs.umb.edu/~jreyes/csit114-fall-2007/project4/filters.html#solarize) might be easiest to write, given the code we already have.
   - Write tests for the `Picture` library. You might have to think carefully about how to test the operations provided in the library.
   - The `Picture` library has a lot of code that is repeated, with minor changes. When a program contains lots of repeated code, it's good programming practice to **refactor** it, to reduce code duplication. One way to do so is to replace the repeated code with a function call. The body of _that_ function contains much of the duplicated code. Try refactoring the `Picture` library.