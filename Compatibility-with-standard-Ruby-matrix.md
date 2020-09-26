### Constructors

Standard Ruby | ? | Where | Differences
:-------------------: | - | ----- | ----
`::new`  | ✔️ |  C | Public. Create matrix with bad random values. Fast.
`::build`    | ✔️ |  Ruby | [Don\'t support usage as `Enumerable`](https://github.com/mmcs-ruby/fast_matrix/issues/17#issue-514137648) ![GitHub issue/pull request detail](https://img.shields.io/github/issues/detail/state/mmcs-ruby/fast_matrix/17). If block wont given, then raised `NotSupportedError`
`::I`    | ✔️ |  Ruby |
` ::[]`   | ✔️ |  Ruby |
`::column_vector`    | ✔️ |  Ruby |
`::columns`  | ✔️ |  Ruby |
`::combine`  | ✔️ |  Ruby |
 `::diagonal` | ✔️ |  Ruby |
 `::empty`    | ✔️ |  Ruby | So empty matrices don\'t supported, just raised `NotSupportedError`
 `::hstack`   | ✔️ |  C |
 `::identity` | ✔️ |  Ruby |
 `::row_vector`   | ✔️ |  Ruby |
 `::rows` | ✔️ |  Ruby | `copy = true` does\'t supported, raised `NotSupportedError`
 `::scalar`   | ✔️ |  C |
 `::unit` | ✔️ |  Ruby |
 `::vstack`   | ✔️ |  C |
 `::zero` | ✔️ |  Ruby |

### Algebra

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#*` |✔️|C|
`#**` |✔️| C |
`#+` |✔️|C|
`#+@` |✔️|C|
`#-` |✔️|C|
`#-@` |✔️|С|
`#/` |✔️| C |
`#adjugate` |✔️| C |
`#cofactor` |✔️| C |
`#cofactor_expansion` |✔️| C |
`#det` |✔️|С|
`#determinant` |✔️|С|
`#eigen` |❌| |
`#eigensystem` |❌| |
`#entrywise_product` |✔️| C |
`#hadamard_product` |✔️| C |
`#first_minor` |✔️| C |
`#inv` |✔️| C |
`#inverse` |✔️| C |
`#laplace_expansion` |✔️| C |
`#lup` |✔️| C |
`#lup_decomposition` |✔️| C |
`#minor` |❌| |
`#rank` |✔️| C |
`#t` |✔️| С |
`#transpose` |✔️| С |
`#tr` |✔️| C |
`#trace` |✔️| С |
`#round` |✔️| C |
`#conj` |✔️| Ruby | Just for compatibility with standard matrix
`#conjugate` |✔️| Ruby | Just for compatibility with standard matrix
`#imag` |✔️| Ruby | Just for compatibility with standard matrix
`#imaginary` |✔️| Ruby | Just for compatibility with standard matrix
`#real` |✔️| Ruby | Just for compatibility with standard matrix
`#rect` |✔️| Ruby | Just for compatibility with standard matrix
`#rectangular` |✔️| Ruby | Just for compatibility with standard matrix


### Comparators

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#==` |✔️|Ruby| [Asymmetric with standart matrix](https://github.com/mmcs-ruby/fast_matrix/issues/9) ![GitHub issue/pull request detail](https://img.shields.io/github/issues/detail/state/mmcs-ruby/fast_matrix/9)
`#eql?` |️✔️|C|

### Index operations

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#[]` |️✔️|C|
`#[]=` |️✔️|C|
`#component` |️✔️|C|
`#element` |️✔️|C|
`#find_index` |❌| |
`#index` |❌| |

### Predicates
Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#antisymmetric?` |✔️| C |
`#diagonal?` |✔️| C |
`#empty?` |✔️| Ruby | Always false
`#hermitian?` |✔️| Ruby |
`#lower_triangular?` |✔️| C |
`#upper_triangular?` |✔️| С |
`#normal?` |✔️| C|
`#orthogonal?` |✔️| C |
`#permutation?` |✔️| С |
`#regular?` |✔️| Ruby |
`#singular?` |✔️| Ruby |
`#skew_symmetric?` |✔️| C |
`#square?` |✔️| Ruby |
`#symmetric?` |✔️| C |
`#unitary?` |✔️| C |
`#zero?` |✔️| C |
`#real?` |✔️| Ruby | Just for compatibility with standard matrix

### TODO SORT

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#coerce` |✔️|Ruby|
`#inspect` |✔️|Ruby|
`#to_s` |✔️|Ruby|
`#collect` |✔️|Ruby|
`#collect!` |❌| |
`#column` |✔️| C |
`#column_vectors` |❌| |
`#combine` |❌| |
`#each` |✔️|Ruby|
`#each_with_index` |✔️|Ruby|
`#freeze` |✔️| C |
`#hash` |❌| |
`#map` |❌| |
`#map!` |❌| |
`#row_count` |✔️|Ruby|
`#row_size` |✔️|Ruby|
`#row_vectors` |❌| |
`#row` |✔️| C |
`#to_a` |❌| |
`#to_matrix` |✔️| Ruby |
