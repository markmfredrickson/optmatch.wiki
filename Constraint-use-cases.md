This page lists several use cases for users specifying constraints on their matching problem. Let us assume a user has created a distance matrix `D` with reasonable sparsity (e.g., through the use of `caliper()` or `exactMatch()`).  

## Balanced or roughly balanced data

Assume the user as roughly equal numbers of treated and control units.

### 1:1 groups

If the user wants 1:1 matched groups, the `pairmatch` function will compute the proper fraction of the treated or control data to drop and the match will likely succeed: `pairmatch(D)`

### 1:1 with some discarded data

If the user wants 1:1 matches, but is willing to give up some portion of the sample size to decrease the average pair distance. In this case, the user will have to use `fullmatch(D, max.controls = 1, min.controls = 1, omit.fraction = ?)` and compute the faction of the control units to drop.

*Suggestion*: provide a function can compute the `omit.fraction` value if every treatment unit is 1:k match (or every control in a k:1 match).

### Minimum average distance 

The user wants the minimal average distance within groups and is willing to throw away control (or treated units), subject to a minimal sample size level. For example, the user would be willing to throw away up to 1/2 of the observations to get the minimal average distance. The exact number of treated and control units per match can be allowed to vary. 

There is currently no direct way to acheive this goal. The user can start iteratively run `fullmatch` and decrease the `omit.fraction` argument until a suitable maximum is found. However, since this will only drop control units, and the user is willing to drop treated units as well, a second step is required.

*Question for further investigation*: will specifying `min.controls = 1` allow dropping treated units?

## Controls greatly outnumber treated

In this set of use cases, the number of control units is much larger than the number of treated units. Naively running fullmatch may result in matches of tens or hundreds of controls matched to a single treatment. In addiiton to conditions above, the user may also be interested in some of the following cases:

### 1:k matches

Here the user wants precisely 1:k matches, discarding no treated units. This is the analog of pair matching in the unbalanced case, and the `pairmatch` function can applied by using the `controls = k`

### 1:1 to 1:k matches

Here the user must use `fullmatch` and set the min and max controls arguments. Again the user must compute the precise `omit.fraction` to use.

### k:1 to 1:k matches

In this use case, the user is willing to accept matched groups of size k + 1, with either controls or treatments being in the majority. Here the user can use `fullmatch(D, min.controls = 1/k, max.controls = k, omit.fraction = ?)`, where the user again has to compute the fraction of the control group to drop. This scenario has interactions between `omit.fraction` and the `min.control` and `max.control` arguments as noted in issue #35.

