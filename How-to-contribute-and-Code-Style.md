### 1.Issues tracking and logging
Currently carbondata uses github issues portal https://github.com/HuaweiBigData/carbondata/issues to track issues, including opendiscussion,bugs and new features.
* Before log the issue, please check whether the similar issue is already logged by some other user.
* If issue is new, create new issue and give detailed description for supporting full discussion. If it is new feature, better to include some design document.
* Users can create pull request and add the pull request link to the issue/feature.

### 2.Creating Pull Request
* Fork the github repository at https://github.com/HuaweiBigData/carbondata if you haven't already.
* Clone your fork, create a new branch, push commits to the branch.
* Consider whether documentation or tests need to be added or updated as part of the change, and add them as needed
* Run all test cases 
* Open a pull request with issue number on title For example:[Issue-36]update README.md
* Please provide the pull request content as per the format for making automatic connection between issue with PR:
  * For example: 
  * Which issue is this PR for : #36
  * PR description : update README 
  

### 3.Code style
* **Indentation**: use 2-space indentation. For function declarations, use 4-space indentation for its parameters when they don't fit in a single line. 
* All statements after “if, for, while, do, …” must always be including in a block with curly braces, and the first curly brace at the same line as “if,for,while,do”. (even if the block only contains one statement),for example:

```
        if (true) {

          println("Hello World!")

        }
```

* Always import packages using absolute paths (e.g. carbondata.util.load) instead of relative ones (e.g. util.load) .No * wildcard imports, do not use wildcard imports in the core files. They can cause problems when adding to the code and in some cases even during refactoring. 
* No unused imports, remove all unused imports.
* Add comments to your code. What is it doing? Do not automatically generate comments and avoid unnecessary comments like: `i++; // increment by one`

**Comment style:**

      /**

       * This is correct multi-line comment. first line

       * second line

       * third line

       */
 

      /** this is not correct, this is not first line

       * this should be first line

       */

For inline comment with the code, use `//` and not `/*  .. */`