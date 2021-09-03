![](https://ohsool-storage.s3.ap-northeast-2.amazonaws.com/github-wiki/projectArc.png)

## ACM(AWS Certificate Manager)
* HTTPS 프로토콜을 연결하기 위해 AWS의 인증서 관리 서비스 통해 ssl 인증서를 등록하였다.
* 도메인 이름 통해 검증 및 식별하기 때문에 ACM 인증서 요청시 도메인을 소유하고 있는지 확인해야한다.
* 유효기간은 생성일로부터 13개월이다.




## Route53
AWS에서 제공하는 DNS (Domain Name Service)이다.

### 일반 DNS와 Route53의 다른점
#### 일반 DBS
* 일반 DNS 동작 과정은 `네트워크 통신을 위해 IP를 찾아가는 과정`
* 도메인 등록 시 네임서버 지정

#### Route53
* Route53에서 네임서버를 할당받은 후 도메인 등록 대행기관에 저장

### Route 53의 특징
* 특정 포트에 대한 모니터링 가능
* L4 기능 탑재 --> Server Load Balancing 가능
* GSLB 기능 탑재 --> Global Server Load Balancing 으로 지역 상관없이 부하를 분산해주는 기능 