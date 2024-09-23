For the token signing algorithm, we have optimize to be fast and minimal. And here's benchmark of signing function in Strawhouse:
```
goos: linux
goarch: amd64
pkg: backend/util/signature
cpu: 12th Gen Intel(R) Core(TM) i7-12700T
BenchmarkGenerate
BenchmarkGenerate-8              4511002             285.9 ns/op             56 B/op          2 allocs/op
BenchmarkExtractPathSlice
BenchmarkExtractPathSlice-8    527991134             2.263 ns/op              0 B/op          0 allocs/op
BenchmarkVerify
BenchmarkVerify-8                4931306             248.7 ns/op             32 B/op          1 allocs/op
BenchmarkComparisonMinio
BenchmarkComparisonMinio-8             5         214633843 ns/op          22958 B/op        156 allocs/op
BenchmarkComparisonS3
BenchmarkComparisonS3-8                1        4013147039 ns/op         128808 B/op       1477 allocs/op
PASS
ok      backend/util/signature  10.637s
```

<details>
  <summary>Reference</summary>

   - Internal benchmark
        <a href="https://github.com/strawstacks/strawhouse/tree/initialize-core/backend/util/signature">strawhouse/backend/util/signature</a>

   - External benchmark (for comparison)
       ```
       package signature
       
       import (
           "context"
           "github.com/minio/minio-go/v7"
           "testing"
           "time"
       
           "github.com/aws/aws-sdk-go-v2/aws"
           "github.com/aws/aws-sdk-go-v2/config"
           "github.com/aws/aws-sdk-go-v2/service/s3"
       )
       
       func BenchmarkComparisonMinio(b *testing.B) {
           minioClient, _ := minio.New("play.min.io", &minio.Options{})
       
           for n := 0; n < b.N; n++ {
               _, _ = minioClient.PresignedGetObject(context.Background(), "test1", "aaa/bbb", 10*time.Minute, nil)
           }
       }
       
       func BenchmarkComparisonS3(b *testing.B) {
           cfg, _ := config.LoadDefaultConfig(context.TODO(), config.WithRegion("us-west-1"))
           s3Client := s3.NewFromConfig(cfg)
           presignClient := s3.NewPresignClient(s3Client)
       
           for n := 0; n < b.N; n++ {
               _, _ = presignClient.PresignGetObject(context.TODO(), &s3.GetObjectInput{
                   Bucket: aws.String("test1"),
                   Key:    aws.String("aaa/bbb"),
               }, s3.WithPresignExpires(10*time.Second))
           }
       }
       ```
</details>