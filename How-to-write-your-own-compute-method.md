The formula method of the `match_on` generic function provides users a way to specify their matching problems using a standard `R` formula and an optional distance calculation method. For example:

    match_on(Z ~ X1 + X2 + X3, data = my.data.frame, method = "mahalanobis")

Which provides a treatment by control matrix of distances computed using the Mahalanobis distance (Euclidean distance scaled by the covariances of the dimensions) between treated and control units on the variables `X1`, `X2` and `X3`.

Users can specify other methods for computing distance. At the time of this writing their is only a "euclidean" option. If you wish to provide your own distance computing method, you should implement a function named `compute_YOURMETHOD`, where "YOURMETHOD" will be used in the call to `match_on` (e.g. `match_on(Z ~ X1, method = "YOURMETHOD"`). Your function should have the following signature:

    compute_YOURMETHOD(z, data) -> function(index, data)

Where `z` will be the treatment indicator specified in the user's formula, and `data` will be the model frame that is created from the formula, either passed directly from the environment or the user. Your function should return a new function that takes two arguments: `data` will again be the data created by the user; `index` is a matrix of two columns, representing the pairs of treated and control units that are valid comparisons (given any `within` arguments passed to `match_on`). The first column is the row name or id of the treated unit in the `data` object. The second column is the id for the control unit, again in the `data` object. For each of these pairs, the function should return the distance between the treated unit and control unit.

To illustrate, here is a compute function to that generates the maximum absolute difference on any variable specified in the formula:

    compute_maximum <- function(z, data) {
      function(index, data) {
        apply(index, 1, function(tcpair) {
          max(abs(data[tcpair[1], ] - data[tcpair[2], ])) 
        })
      }
    }
