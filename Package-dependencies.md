# Dependencies for optmatch package

This page notes package dependencies under consideration.  It's also a place to note potential liabilities or conflicts that might result from those dependencies.

As of this writing, the released version of the package (7.3) depends only on base R.  But the s4 branch would introduce dependencies on the testthat package and on the methods package.  Other changes under consideration (by BH) might introduce  a soft ("suggests") dependency on the sandwich package and/or a soft or hard ("depends") dependency on SparseM.

Feel free to add to this page and/or email the package development team (MF, BH,...?) with comments.