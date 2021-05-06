## Next Release - v1.11.0

### New Features
* Matrix Improvements
  * `walk` method to map a function to all values without mutation or returning a value
  * `MatrixFactory` creates more matrix types
  * `MatrixFactory::createNumeric` to create `NumericMatrix` types
  * `MatrixFactory::createFromRowVector`
  * `MatrixFactory::createFromColumnVector`
  * Internal `ObjectMatrix` improvements
    * Add `trace`
    * Add `scalarMultiply`
  * Add initial `ComplexMatrix`
* Sample data People

### Improvements
* Bug fixes
  * Issue 414 fixed - PCA/Eigenvalue convergence
  * Issue 413 fixed - matrix solve with singular matrix using RREF

### Backwards Incompatible Changes
* See migration guide for backwards incompatible changes
