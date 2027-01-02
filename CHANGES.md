##### Clafer Model Wiki Data Version 0.7.1, Unreleased

* For Clafer 0.7.1.

* Clafer Cheat Sheet: updated to 0.7.0, with indexed sequences, `for` and `if`, parameterized abstract clafers, aggregates with `where`, closures, bitvectors, and proofs with k-induction.

* All the models were checked with Clafer 0.7.0. Fixed models that had no instances: Merchandise Financial Planning, Modeling communication topology, Modeling Quality 4 (also 2 and 3, and the sums of 3 and 4), and an example of Name Resolver Specification. MOO/BerkeleyDB, MOO/MobilePhone and Adding Quality set the integer range they need: BerkeleyDB had no instances, and the other two missed optimal ones.

* The solver is called by its project name, [Choco-solver](https://choco-solver.org/), instead of "Choco".

* Links point to the Java tools' renamed repository, [gsdlab/clafer-java](https://github.com/gsdlab/clafer-java) (formerly gsdlab/chocosolver).

* Front Page: announcement of 0.7.0. Tutorial: it was written for Clafer 0.3.6.1, and its examples also work with Clafer 0.7.0.

* Links use the new default branch `main` of the tools' repositories.

##### Clafer Model Wiki Data Version 0.6.1, Dec 22, 2026

* Clafer Cheat Sheet: how to give a real an exact value without a finite decimal expansion, e.g., 54/17, with a product constraint (`[ val * 17 = 54 ]`), as gsdlab/clafer#137 has it.

* Add Java-first compiler and solver commands to the command-line page and cheat sheet, including core/provenance output and bounded assertion checking. Mark the historical Haskell argument model and JavaScript export examples as legacy workflows.
