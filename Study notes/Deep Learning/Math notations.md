### Sets and intervals

![[Screenshot 2026-12-17 at 21.21.45.png]]

### Terminology

![[Pasted image 20261218185013.png]]

### Indexing and slicing

![[Pasted image 20261218203341.png|492]]![[Pasted image 20261218203155.png]]

### Matrix transpose

![[Pasted image 20261218204313.png]]

Rows become columns.
Vectors become rows from 1D column.
Scalar has its own transpose (a =$a^T$ )

### Datasets

![[Pasted image 20261218204641.png]]

### Matrix operations

- Matrix addition
	- Matrices must be same shape
- Matrix multiplication
	- columns must be same as other matrix rows
	- Ax (matrix * vector) gives a vector
- Matrix dot product
	- Row and column vector product
	- They must be the same shape
	- Result in a scalar
	- C(i,j) = A(i, :) * B(:, j)

![[Screenshot 2026-12-22 at 14.00.10.png]]

### Element-wise operations

- Unary function f is applied on each component which preserves shape
	- Inherent parallelism
- Some functions are applied to tensor as a whole
	- These do not have inherent parallelism