# initialize(rows_count, columns_count)
Creates a new matrix with a given number of rows and columns.

The fastest way to create a matrix, but the matrix is filled with unpredictable values!!

# build(row_count, column_count)
Creates a new matrix with a given number of rows and columns. It fills the values by calling the given block, passing the current row and column. Returns an enumerator if no block is given.
```ruby
m = Matrix.build(2, 4) {|row, col| col - row }
# => Matrix[[0, 1, 2, 3], [-1, 0, 1, 2]]
```
```ruby
m = Matrix.build(3) { rand }
# => a 3x3 matrix with random elements
```

# zero(row_count, column_count)
Creates a zero matrix.
```ruby
m = Matrix.zero(2, 2)
# => Matrix[[0, 0], [0, 0]]
```