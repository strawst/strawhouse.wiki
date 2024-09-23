For the token signing algorithm, we have optimize to be fast and minimal. And here's benchmark of signing function in Strawhouse:
```
goos: linux
goarch: amd64
pkg: backend/util/signature
cpu: 12th Gen Intel(R) Core(TM) i7-12700T
BenchmarkGenerate
BenchmarkGenerate-8              4313817               274.7 ns/op            56 B/op          2 allocs/op
BenchmarkExtractPathSlice
BenchmarkExtractPathSlice-8     512923015                2.282 ns/op           0 B/op          0 allocs/op
BenchmarkVerify
BenchmarkVerify-8                4741437               248.1 ns/op            32 B/op          1 allocs/op
BenchmarkComparisonMinio
BenchmarkComparisonMinio-8             5         215453448 ns/op           37412 B/op        157 allocs/op
PASS
ok      backend/util/signature  6.471s
```