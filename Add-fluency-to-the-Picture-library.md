## Overview
In this part of the assignment, we'll modify the `Picture` library, to make it more fluent. In particular, we want to make it easier for users of this library to compose multiple operations on pictures, without needing to load and save a new picture each time.

## Add fluency to the `Picture` library
In the `pioneer.pictures` package, modify the functions in `Picture.scala` so that the operations are easier to compose. Also, modify `PictureProgram.scala` so that it uses the new functions correctly. 

Here are a few comments:
  - In your program, if you want to use the picture that comes with the code, call:
    ```scala
    resource("/image.png")
    ```
    which will give the location of that picture on your hard drive.
  - Feel free to change the names of the operations, if you feel like they aren't clear or consistent.
  - You probably won't need to change much inside each function. In particular, you shouldn't need to change the parts of the function that perform the pixel-by-pixel operations.
  - Don't commit any new images to your repository. 

## Reflection questions
Goal: make it easier to compose without loading / save each time. Is there anything that is still annoying or that you don't like about this change? Is there anything you'd like to do with images that the current library won't let you? (Apart from adding new filters that are like the ones we already have.)

## Bonus
   - Implement another filter
      - https://www.cs.umb.edu/~jreyes/csit114-fall-2007/project4/filters.html (focus on the pseudocode algorithms)
        - https://www.cs.umb.edu/~jreyes/csit114-fall-2007/project4/filters.html#solarize
   - Refactor code