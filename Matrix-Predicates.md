# antisymmetric?()
Returns true if this is an antisymmetric matrix. Raises an error if matrix is not square.
```ruby
m = Matrix[
[ 0, 1, -3], 
[-1, 0, -5], 
[ 3, 5,  0]]
m.antisymmetric?
# => true
```