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
:-------------------: | - | ----- | ----
`#+`  | ✔️ |  C | Faster.
`#*`  | ✔️ |  C | Faster.
`#determinant`  | ✔️ |  C | Faster.