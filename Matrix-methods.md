<table>
<tr><th colspan="5" style="text-align:center">Constructors</th></tr>
  <tr>
    <td>
      <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Constructors#initializerows_count-columns_count">
      <code>::new</code></a>
    </td>
    <td>Creates a random number matrix of a given size</td>
  </tr>
  <tr>
    <td><a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Constructors#buildrow_count-column_count">
      <code>::build</code>
      </a></td>
    <td>Creates a matrix by applying a block</td>
  </tr>
  <tr>
    <td>
      <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Constructors#in">
      <code>::I</code></a></td>
    <td>Alias for: identity</td>
  </tr>
  <tr>
    <td>
      <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Constructors#identityn">
      <code>::identity</code></a></td>
    <td>Creates an identity matrix</td>
  </tr>
  <tr>
    <td>
      <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Constructors#rows">
      <code>::[]</code></a></td>
    <td>Creates a matrix where each argument is a row</td>
  </tr>
  <tr>
    <td><a><code>::column_vector</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::columns</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::combine</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::diagonal</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::empty</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::hstack</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::row_vector</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::rows</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::scalar</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::unit</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::vstack</code></a></td>
    <td></td>
  </tr>
  <tr>
    <td><a><code>::zero</code></a></td>
    <td></td>
  </tr>


<tr><th colspan="5" style="text-align:center">Algebra</th></tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#m">
            <code>#*</code></a></td>
        <td>Matrix multiplication</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#other">
            <code>#**</code></a></td>
        <td>Matrix exponentiation</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#m-1">
            <code>#+</code></a></td>
        <td>Matrix addition</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#">
            <code>#+@</code></a></td>
        <td>Unary plus</td>
    </tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#addm">
            <code>#add!</code></a></td>
        <td>Addition with a given matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#-m">
            <code>#-</code></a></td>
        <td>Matrix subtraction</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#-">
            <code>#-@</code></a></td>
        <td>Unary minus</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#subm">
            <code>#sub!</code></a></td>
        <td>Subtraction from a given matrix.</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#other-1">
            <code>#/</code></a></td>
        <td>Matrix division (multiplication by the inverse)</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#adjugate">
            <code>#adjugate</code></a></td>
        <td>Returns the adjugate of the matrix.</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#abs">
            <code>#abs</code></a></td>
        <td>Absolute value of each element.</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#cofactorrow-column">
            <code>#cofactor</code></a></td>
        <td>Multiplying the first minor by (-1)**(row + column)</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#determinant">
            <code>#determinant</code></a></td>
        <td>Determinant of the matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#det">
            <code>#det</code></a></td>
        <td>Alias for: determinant</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#laplace_expansionrow-nil-column-nil">
            <code>#laplace_expansion</code></a></td>
        <td>Equivalent to the determinant method</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#cofactor_expansionrow-nil-column-nil">
            <code>#cofactor_expansion</code></a></td>
        <td>Alias for: laplace_expansion</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#conjugate">
            <code>#conjugate</code></a></td>
        <td>Returns the matrix unchanged</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#conj">
            <code>#conj</code></a></td>
        <td>Alias for: conjugate</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#hadamard_productother">
            <code>#hadamard_product</code></a></td>
        <td>Hadamard product</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#entrywise_productother">
            <code>#entrywise_product</code></a></td>
        <td>Alias for: hadamard_product</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#first_minorerow-column">
            <code>#first_minor</code></a></td>
        <td>Deletes given row and column</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#inverse">
            <code>#inverse</code></a></td>
        <td>Returns the inverse of the matrix.</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#inv">
            <code>#inv</code></a></td>
        <td>Alias for: inverse</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#rank">
            <code>#rank</code></a></td>
        <td>Returns the rank of the matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#roundndigits--0">
            <code>#round</code></a></td>
        <td>Rounds each element</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#transpose">
            <code>#transpose</code></a></td>
        <td>Creates a new matrix by transposing</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#t">
            <code>#t</code></a></td>
        <td>Alias for: transpose</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#trace">
            <code>#trace</code></a></td>
        <td>Sum of diagonal elements</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#tr">
            <code>#tr</code></a></td>
        <td>Alias for: trace</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#imaginary">
            <code>#imaginary</code></a></td>
        <td>Returns a zero-matrix of the same size</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#imag">
            <code>#imag</code></a></td>
        <td>Alias for: imaginary</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#real">
            <code>#real</code></a></td>
        <td>Returns the matrix unchanged</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#rect">
            <code>#rect</code></a></td>
        <td>Returns the real and imaginary parts of the matrix.</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Algebra#rectangular">
            <code>#rectangular</code></a></td>
        <td>Alias for: rect</td>
    </tr>


<tr><th colspan="5" style="text-align:center">Comparators</th></tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#eqlother">
            <code>#eql?</code></a></td>
        <td>Checking matrices for equality</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#value">
            <code>#==</code></a></td>
        <td>Checking matrices for equality</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#other">
            <code>#>=</code></a></td>
        <td>Check for greater than or equa</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#other-1">
            <code>#<=</code></a></td>
        <td>Check for less than or equa</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#other-2">
            <code>#></code></a></td>
        <td>Check for greater</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Comparators#other-3">
            <code>#<</code></a></td>
        <td>Check for less</td>
    </tr>
    
<tr><th colspan="5" style="text-align:center">Predicates</th></tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#antisymmetric">
            <code>#antisymmetric?</code></a></td>
        <td>Checks the matrix for antisymmetry</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#diagonal">
            <code>#diagonal?</code></a></td>
        <td>Checks the diagonality of the matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#empty">
            <code>#empty?</code></a></td>
        <td>Check the matrix for emptiness</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#hermitian">
            <code>#hermitian?</code></a></td>
        <td>Alias for: symmetric?</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#lower_triangular">
            <code>#lower_triangular?</code></a></td>
        <td>Check the matrix for lower triangularity</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#upper_triangular">
            <code>#upper_triangular?</code></a></td>
        <td>Check the matrix for upper triangularity</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#normal">
            <code>#normal?</code></a></td>
        <td>Checking the normality of the matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#orthogonal">
            <code>#orthogonal?</code></a></td>
        <td>Checking the matrix for orthogonality</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#permutation">
            <code>#permutation?</code></a></td>
        <td>Checks if the matrix is a permutation matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#regular">
            <code>#regular?</code></a></td>
        <td>Checking whether the matrix is regular</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#singular">
            <code>#singular?</code></a></td>
        <td>Checking whether the matrix is singular</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#skew_symmetric">
            <code>#skew_symmetric?</code></a></td>
        <td>Alias for: antisymmetric?</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#square">
            <code>#square?</code></a></td>
        <td>Check if the matrix is square</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#symmetric">
            <code>#symmetric?</code></a></td>
        <td>Check if the matrix is symmetric</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#unitary">
            <code>#unitary?</code></a></td>
        <td>Check if the matrix is unitary</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#zero">
            <code>#zero?</code></a></td>
        <td>Check if the matrix is zero-matrix</td>
    </tr>
    <tr>
        <td>
            <a href = "https://github.com/mmcs-ruby/fast_matrix/wiki/Matrix-Predicates#real">
            <code>#real?</code></a></td>
        <td>Always return true</td>
    </tr>
</table>

