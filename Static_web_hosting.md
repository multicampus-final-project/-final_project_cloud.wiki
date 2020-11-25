# AWS Static Web Hosting



- Amazon Guide 링크 : [Amazon S3 Web hosting](https://docs.aws.amazon.com/ko_kr/AmazonS3/latest/user-guide/static-website-hosting.html)



## S3로 간단하게 정적 웹 호스팅 하는 방법



### S3 버킷 setting

1. 웹 호스팅을 활성화할 S3 버킷 생성
2. 웹 호스팅 활성화
   - 속성 > 정적 웹 사이트 호스팅 활성화
   - 인덱스 문서와 오류 문서 설정
3. index.html 과 error.html 을 버킷에 추가



### S3 버킷 접근 권한 설정

1. 권한 > 퍼블릭 액세스 차단 비활성화

2. 확인 입력하고 설정 저장

3. 버킷의 권한 > 버킷 정책 수정

   - `Resource`의 `example.com`을 해당 버킷의 이름으로 변경

   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "PublicReadGetObject",
               "Effect": "Allow",
               "Principal": "*",
               "Action": [
                   "s3:GetObject"
               ],
               "Resource": [
                   "arn:aws:s3:::example.com/*"
               ]
           }
       ]
   }
   ```

4. 웹 호스팅 테스트

   - 속성 > 정적 웹 사이트 호스팅 > 버킷 웹 사이트 엔드포인트로 브라우저에서 접근

     http://**버킷 이름**.s3-website-us-east-1.amazonaws.com



