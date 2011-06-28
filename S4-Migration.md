This document attempts to list some of the places where we want to solidify conventions that have emerged in the optmatch codebase as formal classes or opportunities to use classes and methods to make optmatch easier for end users. See the `s4` branch for work in progress.

## Distance Specifications

The first step of bipartite matching is creating a representation of the distances between treatment and control units. The canonical representation in the literature is a control by treatment matrix of entries, some of which may have infinite value representing unmatchable pairs. We might replace that matrix by a sparse representation where only finite entries are stored. If we consider the problem as a network with edges weighted by distance, we might break the problem into connected components, each of which is one of the matrix representations. The question arises how to handle all of these representations with an eye towards efficiency of space and computation.

### Distance matrices

The `matrix` class already exists and is used throughout Optmatch. Finite entries indicate distance, infinite entries indicate non-matchable pairs. For small or dense problems (i.e. most entries are finite), it is hard to improve upon the basic matrix class.

For more sparse problems (for example, stratifying on one or more blocking factors), a sparser representation is called for. The new S4 class `InfinitySparseMatrix` represents these problems, and is the default return type from functions that create sparse descriptions (e.g. `caliper`). The class does not support matrix algebra found in the `SparseM` or `Matrix` packages, but we suspect this will not be readily needed by people creating distance matrices. It does support methods for manipulation such as `subset`, `cbind`, `rbind`, `t`, and element-wise arithmetic. Coercion to and from matrices is also supported via `as.InfinitySparseMatrix` and `as.matrix`, respectively. These matrices support row and column names. Joining operations give precedence to names, such that two ISMs with the same row names in different order will create the appropriate `cbind`ed matrix. The class inherits from `numeric` so scalar operations work on the finite entires, as do functions like `mean` and `sum` that process vectors.

While subject to change, the internal representation of the ISM class is composed of the following slots:

- `.Data` holds the finite entries. This is accessed by default for scalar operations, e.g. `2 * x`.
- `cols` is a vector of column ids the same length as `.Data`
- `rows` likewise for row ids. Between `cols` and `rows`, we know the location of each item in `.Data`
- `rownames` holds the names of the rows (optional)
- `colnames` holds the names of the columns (optional)
- `dimension` is a two element list of the number of rows and columns. Usually set automatically during creation.

For sparse representations we could in principle use classes from the SparseM or Matrix packages; however, our running impression is that their orientations are different enough from ours that it would be better to create our own class or classes.  (We are not doing very heavy matrix algebra. It does not appear that SparseM supports row/column names, while Matrix does. These names are nice to have for later joining of the matching to the original data.)

The S3 `optmatch.dlist` class has been deprecated. 

### Class Unions

One interesting tool at our disposal is R's "class union" (see Chambers (2008) chapter 9 for more details). A class union would allow us to mark any data type as a "DistanceSpecification," that is one of the representations above. From what I can tell, this is mostly useful composing a DistanceSpecification into another S4 object. Any of the allowable representations would could be put in the slot. The exact code might look something like (using the old S3 class name):

`setClassUnion("DistanceSpecification", c("matrix", "matrix.csr", "optmatch.dlist")`

### Methods

To my knowledge, R has no concept similar to Java's interfaces or Clojure's protocols: sets of methods that implementing objects are required to have. We will have to reply on testing to make sure that all methods for the various distance specifications above are implemented for each concrete type. Where possible, we may be able to write generic methods that refer to the class union.

#### Preparing for matching

The Fortran code that performs the network flow algorithm takes as a list of nodes and list of edges as inputs. Right now, that activity is hard coded in `fmatch()`. I purpose a method `prepareMatching` for each of the supported types that returns these lists. Checking these lists for correctness will still be the responsibility of the original fmatch function. The current fmatch function is most of the implementation of `prepareMatching.matrix`. 

#### Combining distances

These objects should be combinable within and across concrete types using cbind, rbind, etc. So far, we mostly have questions.

1. To what degree can this be done with coercion from one format to another? We do not want to instantiate potentially large sparse representations.
2. When do we want to treat missing entries as infinite and when do we want to throw errors?

Both matrix and matrix.csr support cbind and rbind within the same class. Trying to bind the two classes, however, fails. 

#### Calipers and arithmetic 

Again, more questions than answers so far. 

1. Like the combining methods, how do we work across classes? 
2. Can we use dispatch on both arguments to make the code cleaner? E.g. if one argument is sparse (either the first or second), we want to be careful about expanding the data.

Adding a finite matrix and a matrix.csr is successful. However, matrices with infinite entries fail. We could overcome this issue by turning all infinite entires to zero and adding. This of course begs the next question, how to make zeroness sticky -- that is 1 + 0 = 0, for the purposes of the sparse matrix. We would need to use the original infinite entries in both the matrices to create a flag of values to remove.

For calipers, we could replace the + notation with * notation. e.g. dist1 * caliper(...). If the caliper returned a 0/1 matrix of valid entries, the operation would be successful. This would probably require changing the handling of non-matches for all representations. Plain matrices would also have to represent non-matches as zero (e.g. if dist1 above was a large but dense matrix)

#### Summaries and statistics

Any functions that express summary information should turned into generic functions with methods for the different types. 

### Lazy Evaluation

Can we use lazy evaluation and short circuiting to avoid computing distances that are later removed by a caliper? For example, if a caliper sets an entry to infinity based on an exact matching requirement, can we avoid spending computations on computing distances that will eventually be turned into infinity?

## Matches

Matches are currently a S3 style factor class with some required attributes. We should make this more formal with an S4 definition that has slots for the old attributes.