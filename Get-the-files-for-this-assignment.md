[repo]: https://github.com/pioneer-dsl-2018/scala-and-fluency
[assignment workflow]: https://pioneer-dsl-2018.github.io/resources/Assignment-HOWTO.html
[Schoology]: https://app.schoology.com/course/1448538421/updates

## Overview
In this part of the assignment, you'll get the code from GitHub to your own computer. There's nothing to turn in for this part of the assignment; but you'll want to make sure the code is properly loaded in IntelliJ before moving on.

## Fork the repository and create your local clone
Use our [assignment workflow] to fork the [repository][repo] for this assignment and checkout a local clone of your fork on your computer.

## Load the code into IntelliJ
To load the code into IntelliJ, follow these steps:
  1. Open IntelliJ. _(If this is the first time you're opening IntelliJ, you might be asked to configure it. Feel free to do so or skip this step.)_
  1. From the splash screen, select `Import Project`. Find the directory of your local clone and click `Open`.
  1. Select the option `Import project from external model` and choose `sbt`. Click `Next`.
  1. Click `Finish`.
  1. IntelliJ will read the files and configure the project, which might take a little while. When it's done, you'll see a list of folders and files on the left side of IntelliJ.

### Directory structure
The code for this assignment (and for all Scala assignments) contains several folders and files. The structure is perhaps more complex than is necessary for a simple program; but it's standard for professional Scala programs. Here's a brief description of that structure:

   - **`.idea`** A folder that contains IntelliJ configuration for this project. You won't need to modify this folder, and you shouldn't commit it to GitHub.
   - **`project`** A folder that contains Scala configuration (and other files) for this project. You won't need to modify this folder, and you shouldn't commit it to GitHub. (This folder may not show up until you run a program for the first time.)
   - **`src`** The code for this project. We'll modify files in this folder, and I'll describe it in more detail later in the assignment.
   - **`target`** A folder that contains generated code for this project. You won't need to modify this folder, and you shouldn't commit it to GitHub. (This folder may not show up until you run a program for the first time.)
   - **`.gitignore`** A file that describes which other files in this directory should _not_ be included in the repository.
   - **`build.sbt`** A file that contains Scala configuration for this project. You won't need to modify this file.
   - **`discussion-questions.md`** A file where you'll write an estimate of how long you spent on this assignment and include your discussion questions for our next meeting.
   - **`README.md`** The repository's README file. You won't need to modify this file.
   - **`reflection.md`** A file where you'll write some of your thoughts, at the end of the assignment.

## Make sure the code is loaded properly
Let's double-check that your code is loaded and that IntelliJ is properly configured for Scala. We'll do so by running some tests that I've included with this project. To run the tests:
   1. Expand the `src` folder, then keep expanding the following folders: `test` > `scala` > `pioneer.practice`.
   1. Inside this folder, you should see the file `PracticeTests`. Right-click on the file and select `Run 'Practice Tests'`. 
   1. IntelliJ will compile the code, which may take awhile. Once the code is compiled, IntelliJ will run the tests and display the results in the bottom pane. 
   1. If IntelliJ says that 9 tests ran and 8 tests failed, then everything is working as expected! (The failing tests are because we haven't written any code yet.) If you're not able to run the tests, post a message on [Schoology], with as much descriptive detail as you can (e.g., the steps you took, what happened, any error messages, screen shots, etc.).
![running-tests](https://user-images.githubusercontent.com/2831333/37551783-dcc6139a-2964-11e8-9174-9cda112182c4.png)


## Next steps
Now that the code is loaded in IntelliJ, you're ready to 
[[start coding|Implement-and-test-a-few-Scala-functions]]!