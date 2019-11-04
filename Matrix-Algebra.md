# *(m)
Matrix multiplication.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 * m2
# => Matrix[[3, 4], [7, 8]]
```

# transpose()
Creates a new matrix by transposing.
```ruby
m = Matrix[[1, 2, 3], [4, 5, 6]]
m.transpose
# => Matrix[[1, 4], [2, 5], [3, 6]]
```

# +(m)
Matrix addition.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 + m2
# => Matrix[[2, 2], [4, 6]]
```

# -(m)
Matrix subtraction.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 - m2
# => Matrix[[0, 2], [2, 2]]
```

# fill!(number)
Fills the matrix with the given values.
```ruby
m = Matrix.new(2, 2)
m.fill!(3)
# => Matrix[[3, 3], [3, 3]]
```

# abs()
Creates a matrix by taking the absolute value of each element.
```ruby
m = Matrix[[1, -3], [0, -4]]
m.abs()
# => Matrix[[1, 3], [0, 4]]
```

# determinant()
Returns the determinant of the matrix.
```ruby
m = Matrix[[7,6], [3,9]]
m.determinant
# => 45
```

# first_minore(row, column)
Returns the submatrix obtained by deleting the specified row and column.
```ruby
m = Matrix[[1, 2, 3], [4, 5, 6], [7, 8, 9], [0, 1, 2]]
m.first_minore(2, 2)
# => Matrix[[1, 2], [4, 5], [0, 1]]
```

# cofactor(row, column)
Returns the (row, column) cofactor which is obtained by multiplying the first minor by (-1)**(row + column).
```ruby
m = Matrix.diagonal(9, 5, -3, 4)
m.cofactor(1, 1)
# => -108
```

# rank()
Returns the rank of the matrix. Can give erroneous results because to lack of accuracy.
```ruby
m = Matrix[
  [1, 2, 3, 4, 5],
  [1, 2, 3, 5, 5],
  [0, 0, 0, 5, 0],
  [2, 2, 2, 2, 2]
]
m.rank
# => 3
```

# round(ndigits = 0)
Returns a matrix with entries rounded to the given precision (see Float#round).