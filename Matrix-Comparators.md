# eql?(other)
Checking matrices for equality.
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 2], [3, 4]]
m1.eql?(m2)
# => true
```
```ruby
m1 = Matrix[[1, 2], [3, 4]]
m2 = Matrix[[1, 2], [3, 4], [5, 6]]
m1.eql?(m2)
# => false
```

# ==(value)
Checking matrices for equality. Works not only with FastMatrix:: Matrix.
```ruby
require 'matrix'
m1 = FastMatrix::Matrix[[1, 2], [3, 4]]
m2 = ::Matrix[[1, 2], [3, 4]]
m1 == m2
# => true
```

# >=(other)
Returns true if each element of the first Matrix is greater than or equal to the corresponding element of the second.

```ruby
      m1 = Matrix[[1, 2, 3], [-3, 2, 1]]
      m2 = Matrix[[1, 2, 3], [-3, 2, 1]]
      m2 >= m1
      # => true
```

```ruby
      m1 = Matrix[[1, 2, 3], [3, 2, 1]]
      m2 = Matrix[[3, 3, 3], [-3, 3, 3]]
      m2 >= m1
      # => false
```

# <=(other)
Returns true if each element of the first Matrix is less than or equal to the corresponding element of the second.

```ruby
      m1 = Matrix[[1, 2, 3], [3, 2, 1]]
      m2 = Matrix[[1, 1, 1], [1, 1, 1]]
      m2 <= m1
      # => true
```

```ruby
      m1 = Matrix[[1, 2, 3], [3, 2, 1]]
      m2 = Matrix[[3, 3, 3], [-3, 3, 3]]
      m2 <= m1
      # => false
```

# >(other)
Returns true if each element of the first matrix is greater than the corresponding element of the second.

```ruby
m1 = Matrix[[1, 2, 3], [3, 2, 1]]
m2 = Matrix[[2, 3, 6], [4, 4, 4]]
m2 > m1
# => true
```

```ruby
m1 = Matrix[[1, 2, 3], [3, 2, 1]]
m2 = Matrix[[2, 3, 3], [4, 4, 4]]
m2 > m1
# => false
```
# <(other)
Returns true if each element of the first matrix is less than the corresponding element of the second.

```ruby
      m1 = Matrix[[1, 2, 3], [-3, 2, 1]]
      m2 = Matrix[[0, 1, 0], [-5, 1, -1]]
      m2 < m1
      # => true
```

```ruby
      m1 = Matrix[[1, 2, 3], [-3, 2, 1]]
      m2 = Matrix[[1, 2, 3], [-3, 2, 1]]
      m2 < m1
      # => false
```
