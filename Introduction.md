Welcome to the R wiki!

# Introduction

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
Can be done using the below methods. Only works if coercion is possible, else returns NA in place of all the elements.
```R
as.numeric(y)
as.logical(y)
as.character(y)
```

### Lists

```R
x <- list(1, "a", TRUE, 1 + 4i)
```
Output:
```
> x
[[1]]
[1] 1

[[2]]
[1] "a"

[[3]]
[1] TRUE

[[4]]
[1] 1+4i
```
Note that since every elements are different, R prints each element with a double bracket.

### Matrices
These are nothing but special vectors that can be created using the `matrix(nrow, ncol)` method. They are constructed column wise, i.e. when the entries are specified the columns are filled to fill the matrix.
```R
m <- matrix(nrow = 2, ncol = 3) # initializes a 2 x 3 matrix with elements initialized to NA
m <- matrix(1:6, nrow = 2, ncol = 3)
```
Dimensions of a matrix m can be found by using the `dim(m)` function. The full list of attributes (like dimensions, etc) of the matrix m can be obtained by using `attributes(m)` function.

Another way of creating matrix is to create a vector and then to assign dimensions vector to it:
```R
x <- 1:10
dim(x) <- c(2, 5)
```

Yet another way is to bind columns or rows:
```R
x <- 1:3
y <- 10:12

cbind(x, y)
# 1 10
# 2 11
# 3 12

rbind(x, y)
# 1   2   3
# 10  11  12
```

### Factors
Factors are special **integer vectors** where each integer has a label. It is used to represent categorical data. It can be ordered or unordered. 

Example of Unordered would be a factor created using labels Male and Female. Example of an Ordered factor would be a factor created using Low, Medium, High labels. Internally R will use integers to store these labels. Thus the factor is actually an integer vector. The integer values can be found using the `unclass()` function in R.

Eg.:
```R
# Unordered
> x <- factor(c("yes", "no", "yes", "yes", "no"))

> x
[1] yes no  yes yes no 
Levels: no yes

> table(x)
x
 no yes 
  2   3 

> attributes(x)
$levels
[1] "no"  "yes"
$class
[1] "factor"

> unclass(x)
[1] 2 1 2 2 1
attr(,"levels")
[1] "no"  "yes"
```

R gives an integer order based on the alphabetic order of the elements. Eg. In yes/no, n comes before y. So no is 1, yes is 2. If we want to specify the order explicitly we can do so:

```R
> x <- factor(c("yes", "no", "yes", "yes", "no"), levels=c("yes", "no"))

> x
[1] yes no  yes yes no 
Levels: yes no

> attributes(x)
$levels
[1] "yes" "no" 
$class
[1] "factor"

> unclass(x)
[1] 1 2 1 1 2
attr(,"levels")
[1] "yes" "no" 
```
### Missing Values

Denoted by `NA` or `NaN` for undefined math operations.

* `is.na()`
* `is.nan()`
* `NA` values have a class, so there are integer-NA, character-NA, etc.
* `NaN` valye is also `NA` but converse is not true.

```R
> x <- c(NA, 3, 8, NaN, 9)

> is.na(x)
[1]  TRUE FALSE FALSE  TRUE FALSE

> is.nan(x)
[1] FALSE FALSE FALSE  TRUE FALSE
```


### Data Frames

* Used to store tabular data. 
* Each element is a "column", and each column consists of "rows".
* Matrices have every element of the same class. Dataframes can store different class objects in different columns.
* Created using `read.table()`, `read.csv()` OR the `data.frame()` function directly.
* Can be converted to a matrix by calling `data.matrix()` - **coercion** occurs, so data will change.
* Hav a special attribute called `row.names`.

```R
> x <- data.frame( foo = 1:4, bar = c(T, F, T, T) )

> x
  foo   bar
1   1  TRUE
2   2 FALSE
3   3  TRUE
4   4  TRUE

> attributes(x)
$names
[1] "foo" "bar"
$row.names
[1] 1 2 3 4
$class
[1] "data.frame"

> nrow(x)
[1] 4

> ncol(x)
[1] 2
```

### Names

R objects can have names - useful for writing readble code.

Vector:

```R
> x <- 1:3

> names(x)
NULL

> names(x) <- c("foo", "bar", "norf")

> x
 foo  bar norf 
   1    2    3 

> names(x)
[1] "foo"  "bar"  "norf"
```

List:

```R
> x <- list( a=1, b=2, c=3 )
> x
$a
[1] 1

$b
[1] 2

$c
[1] 3
```

Matrix:

```R
> m <- matrix( 1:4, nrow = 2, ncol = 2)

> m
     [,1] [,2]
[1,]    1    3
[2,]    2    4
> dimnames(m) <- list(c("a", "b"), c("x", "y"))

> m
  x y
a 1 3
b 2 4
```
