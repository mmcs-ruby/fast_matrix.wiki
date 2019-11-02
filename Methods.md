# Matrix

## *(m)
Matrix multiplication.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 * m2
# => Matrix[[3, 4], [7, 8]]
```

## column_count()
Returns the number of columns.

## row_count()
Returns the number of rows.

## clone()
Creates a new matrix by copying values.

## transpose()
Creates a new matrix by transposing.
```ruby
m = Matrix[[1, 2, 3], [4, 5, 6]]
m.transpose
# => Matrix[[1, 4], [2, 5], [3, 6]]
```

## +(m)
Matrix addition.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 + m2
# => Matrix[[2, 2], [4, 6]]
```

## -(m)
Matrix subtraction.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 0], [1, 2]]
m1 - m2
# => Matrix[[0, 2], [2, 2]]
```

## fill!(number)
Fills the matrix with the given values.
```ruby
m = Matrix.new(2, 2)
m.fill!(3)
# => Matrix[[3, 3], [3, 3]]
```

## abs()
Creates a matrix by taking the absolute value of each element.
```ruby
m = Matrix[[1, -3], [0, -4]]
m.abs()
# => Matrix[[1, 3], [0, 4]]
```

## >=(m)
Returns true if and only if each element is greater than or equal to the corresponding element of the given matrix.
```ruby
m1 = Matrix[[1, 1], [1, 2]]
m2 = Matrix[[1, 0], [1, -2]]
m1 >= m2
# => true
```
```ruby
m1 = Matrix[[1, 1], [1, 2]]
m2 = Matrix[[1, 3], [1, -2]]
m1 >= m2
# => false
```

## determinant()
Returns the determinant of the matrix.
```ruby
m = Matrix[[7,6], [3,9]]
m.determinant
# => 45
```

## eql?()
Returns true if and only if the two matrices contain equal elements.