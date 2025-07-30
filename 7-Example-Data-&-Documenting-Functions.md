### Example Data
One of the most important things in this package is example data from the dataset _ex.ptmtable_. It is a batch of data files, including the inputs and outputs for functions. All example data begins with "ex." and is stored in the _data_ folder as individual .rda files (or _insit_ directory if it is a non-.rda). It additionally helps if a user wants to view how specific data structures should look. 

<img width="748" height="387" alt="2025-07-30_14-03" src="https://github.com/user-attachments/assets/9e1c3ba3-c332-4595-9e91-e8d99e9d609c" />

You can create one of these files yourself by running _save_ after saving your function output:
> ex.data <- yourfuncton(ex.param1, ex.param2) <br>
save("ex.data", ex.data, file = data.rda) <br>

Note that is very important that ALL example data created this way is run with other example data. Additionally, example inputs (like the ptmtable) should be cut to a reasonable size so the function runs fast and the data itself does not take up a large amount of storage. This is important because example data is used for both testing and running function examples (see below). 
<br>
<br>

### Documenting Functions 
_Most_ of the documentation for functions this packages is updated by programs such as [roxygen2](https://roxygen2.r-lib.org) when `devtools::document()` is ran. This can be edited by changing their "Roxygen Skeletons" (Lines that start with **#'**). These descriptions start with the name of the function OR a very brief line describing what it does. The next lines are a brief description of what it does.

<img width="1694" height="333" alt="2025-07-30_12-17" src="https://github.com/user-attachments/assets/1aee85e5-3a03-4bb4-89bb-1ad564bdd622" />

Here's a brief explanation of the flags we commonly use:
* `@param` Identifies parameters or inputs to a function. It's extremely important, as a pkgdown error can occur if these aren't correct.
* `@return` Is less important, as our rarely actually return anything (assigns to global environment instead), so this doesn't need to be correct. Regardless, it should still describe the things being assigned to the global environment.
* `@export`Tells roxygen which function documentations should be displayed on the website's _Reference_ section (sometimes referred to as the _package index_). There's no good reason to not have this flag. 
<br>

### Examples for Functions
In the above image, you may notice the `@examples` flag. Anything code below this will be ran whenever roxygen wants to create an example (it will do this at the bottom of the popup created by running `?function`. These should use exclusively example data as input, as this prevents us from running the entire pipeline every time we want to show an example. Additionally, you should have it display only a portion of the data, as these data structures are too big to show in their entirety.  

<img width="734" height="459" alt="2025-07-30_14-16" src="https://github.com/user-attachments/assets/2850eb8a-67df-4d00-a3f7-894ca10570d6" />
