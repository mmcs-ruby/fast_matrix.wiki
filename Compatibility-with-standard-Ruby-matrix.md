### Constructors

Standard Ruby | ? | Where | Differences
:-------------------: | - | ----- | ----
`::new`  | ✔️ |  C | Public. Create matrix with bad random values. Fast.
`::build`    | ✔️ |  Ruby | [Don\'t support usage as `Enumerable`](https://github.com/mmcs-ruby/fast_matrix/issues/17#issue-514137648). If block wont given, then raised `NotSupportedError`
`::I`    | ✔️ |  Ruby |
` ::[]`   | ✔️ |  Ruby |
`::column_vector`    | ✔️ |  Ruby |
`::columns`  | ✔️ |  Ruby |
`::combine`  | ✔️ |  Ruby |
 `::diagonal` | ✔️ |  Ruby |
 `::empty`    | ✔️ |  Ruby | So empty matrices don\'t supported, just raised `NotSupportedError`
 `::hstack`   | ✔️ |  Ruby |
 `::identity` | ✔️ |  Ruby |
 `::row_vector`   | ✔️ |  Ruby |
 `::rows` | ✔️ |  Ruby | `copy = true` does\'t supported, raised `NotSupportedError`
 `::scalar`   | ✔️ |  Ruby |
 `::unit` | ✔️ |  Ruby |
 `::vstack`   | ✔️ |  Ruby |
 `::zero` | ✔️ |  Ruby |

### Algebra

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#*` |✔️|C|
`#**` |❌| |
`#+` |✔️|C|
`#+@` |✔️|C|
`#-` |✔️|C|
`#-@` |❌| |
`#/` |❌| |
`#adjugate` |❌| |
`#cofactor` |❌| |
`#cofactor_expansion` |❌| |
`#conj` |❌| |
`#conjugate` |❌| |
`#det` |✔️|С|
`#determinant` |✔️|С|
`#eigen` |❌| |
`#eigensystem` |❌| |
`#entrywise_product` |❌| |
`#hadamard_product` |❌| |
`#first_minor` |❌| |
`#inv` |❌| |
`#inverse` |❌| |
`#laplace_expansion` |❌| |
`#lup` |❌| |
`#lup_decomposition` |❌| |
`#minor` |❌| |
`#rank` |❌| |
`#t` |✔️|С|
`#transpose` |✔️|С|
`#tr` |❌| |
`#trace` |❌| |
`#round` |❌| |


### Comparators

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#==` |✔️|Ruby| Asymmetric with standart matrix [(Issue#9)](https://github.com/mmcs-ruby/fast_matrix/issues/9)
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
`#antisymmetric?` | | |
`#diagonal?` | | |
`#empty?` | | | Always false
`#hermitian?` | | |
`#lower_triangular?` | | |
`#normal?` | | |
`#orthogonal?` | | |
`#permutation?` | | |
`#regular?` | | |
`#singular?` | | |
`#skew_symmetric?` | | |
`#square?` | | |
`#symmetric?` | | |
`#unitary?` | | |
`#upper_triangular?` | | |
`#zero?` | | |

### Сomplex numbers
Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#imag` |❌| |
`#imaginary` |❌| |
`#real` |❌| |
`#real?` |❌| |
`#rect` |❌| |
`#rectangular` |❌| |


### TODO SORT

Standard Ruby | ? | Where | Differences
:-----------: | - | ----- | ----
`#coerce` |✔️|Ruby|
`#inspect` |✔️|Ruby|
`#to_s` |✔️|Ruby|
`#collect` |✔️|Ruby|
`#collect!` |❌| |
`#column` |❌| |
`#column_vectors` |❌| |
`#combine` |❌| |
`#each` |✔️|Ruby|
`#each_with_index` |✔️|Ruby|
`#freeze` |❌| |
`#hash` |❌| |
`#map` |❌| |
`#map!` |❌| |
`#row_count` |✔️|Ruby|
`#row_size` |✔️|Ruby|
`#row_vectors` |❌| |
`#row` |❌| |
`#to_a` |❌| |
`#to_matrix` |❌| |
