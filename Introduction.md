Welcome to the R wiki!

## Introduction

The R System is divided into 2 parts:

1. The "Base" that is downloadable online - contains the fundamental functions and required to run R.
2. Everything else.

One of the drawbacks of R is that Objects myst generally be stored in Physical Memory.

In the R-Console:

```R
# Get the Working Directory
getwd()

# Set the Working Directory
Cmd - D to change the working dir.

# Source/load an R file into the environment
source(“filename.R”) to load a file into the R env.
```

### Assignment operator

`<-` is the assignment operator in R.
```R
x <- 1
print(x)

y <- 1:20
y

# print(x) (explicit-printing)
# x        (auto-printing)
```
Output:
```
> x
> [1] 1
> y
> [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 
> [16] 16 17 18 19 20
```
Note that R considers the variables i.e x as a **vector**, and output shows that its **first element i.e. [1]** is 1. In case of Y, it is a vector of 20 elements.

### Datatypes - R Objects and Attributes

**Everything in R is an Object**

* 5 basic "atomic" classes of objects:
    1. character
    2. numeric
    3. integer
    4. complex
    5. logical (true/false)
* Most basic is the **vector** - which can only contain objects of the same class. Though a **list** which is represented as a vector, can contain objects of different classes. Empty vectors can be created with the `vector()` function.
* Numbers in R are treated as numeric objects (with double precision)
* Explicit integers need to be specified using the `L` suffix. 
```
1 is a number. 1L is an int.
```
* `Inf` is infinity.
* `NaN` is "not a number".

**Attributes**

R Objects can have attributes:
* names, dimnames (dimension names)
* dimensions
* class of the object
* length of the object
* user defined attributes

These can be accessed using `attributes()`.

### Vectors

* Can be created using the `vector()` or the `c()` function. (c stands for catenate)
Eg. 
```R
# using c()
x <- c(0.5, 0.6)     # numeric
x <- c(TRUE, FALSE)  # logical
x <- c(T, F)         # logical
x <- c("a", "b", "c) # character
x <- 1:20            # integer
x <- c(1+3i)         # complex

# using vector function
x <- vector( "numeric", length = 10) # x is a vector of 10 elements with default value 0
```

#### Mixing objects (implicit coercion)
In this case, **coercion** occurs so that every element in the vector is of the **same** class.
```R
y <- c(1.7, "a")      # Common denominator is character here, so R treats this as a character vector.
y <- c(TRUE, 2)       # In R TRUE/FALSE is also 1/0. So R treates this as numeric vector
y <- c("a", FALSE)    # Common denominator is character here, so R treats this as a character vector.
```
#### Explicit coercion
Can be done using the below methods. Only works if coercion is possible, else returns NA.
```R
as.numeric(y)
as.logical(y)
as.character(y)
```

### Lists

```R
x <- list(1, "a", TRUE, 1 + 4i)
```
