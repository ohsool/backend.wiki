## Why MongoDB - Atlas?

### MongoDB를 선택한 이유
* Ohsool 서비스는 사용자가 한 명의 user 이며, 기능적인 측면에서 유저들끼리의 상호작용이 적기 때문에 복잡한 관계형 DB가 필요하지 않다고 판단하였다. 
* 또한, 개발 초기 단계부터 거의 마지막까지 기능들이 추가되고 변경되는 상황이였기에 유연하게 확장이 가능한 NoSQL DB인 MongoDB가 적합하다고 판단하였다.

### NoSQL과 SQL의 차이점
* **NoSQL**
   * 다른 테이블 참조 시 실제로는 속성을 '복제'하여 속하는 방식이기 때문에 중복성이 높아질 수 있으나
   *  복잡한 Join 없이 데이터를 참조할 수 있으므로 Collection(테이블)의 확장성이 용이하다.

* **SQL**
   * 관계를 통한 여러개의 테이블이 분산되어있어 데이터가 정형적이며 중복성이 낮다는 장점이 있다.
   * 하지만 Join 테이블들이 서로를 참조하고 있어 변경 또는 확장이 어렵다는 단점이 있다.
        
### Atlas (DBaaS)를 선택한 이유(Dastabase as a Service)
![](https://media.vlpt.us/images/ysong0504/post/dbf8bb0e-0ccd-4338-8d8b-a471d55468b9/image.png)
> DBaaS 란, DB를 클라우드 환경에서 네트워크를 통해 제공하는 서비스<br>
VPC 란, Virtual Private Cloud의 약자이며 EC2의 네트워킹 계층

AWS Cloud를 프로비저닝 (사용자 요구에 맞게 시스템 자원을 할당)하여 사용자가 정의한 가상 네트워크로 AWS 리소스를 함께 사용 가능. 
IP 주소 범위, 서브넷 등 가상 네트워킹 환경을 제어 가능

* 서버부터, Replica Set, Sharding 등을 포함한 별도의 DB 관리가 필요없다. 
* 현재 서비스에서 사용되고있는 Mongoose와 연동이 간단하다.
* 실시간 모니터링이 간단하다.
* Amazon VPC를 통해 네트워크를 분리하여 보안이 강력하다. (IP whitelists, encryption of data in-flight using TLS/SSL)
    
    
### Mongoose를 선택한 이유

>Mongoose란, Nodejs와 MongoDB를 위한 ODM (Object Data Mapping) 라이브러리

* Javascript object와 DB 데이터를 맵핑하여 호환성이 높고 간편한 CRUD를 가능하게 한다.
* 또한, Mongoose에서 제공하는 데이터 구조는 MongoDB에서 저장되고 있는 구조인 JSON 형태를 정의한 것으로 별도 schema가 없는 MongoDB에서 데이터 타입이나 값의 필수 유무등을 확인할 수 있게 해준다.
* 타 ODM 보다 사용자가 많아 참고할 수 있는 문서가 많으며. 업데이트가 주기적으로 되고 있어 기능적으로 확장할 수 있는 이점이 많다.


## Why Blue/Green

![](https://blog.kakaocdn.net/dn/bOmAAS/btqJjuK7yjo/UTaj6k4tpkZiDPAJ2XQ0RK/img.gif)

* AWS의 다른 기능들과 호환이 쉽고 AWS 사이트를 통해 실시간 모니터링 및 설정이 용이하다는 장점이 있어 선택하게 되었다.
* 무중단 배포를 통해 신규로 배포된 어플리케이션에서 오류가 발생하여도 기존 서버가 작동하고 있기 때문에 사용자 입장에서는 서버 중단없이 서비스를 이용할 수 있다.
    * 사용자가 느끼는 불편함이나 이탈을 최소화 할 수 있으며,
    * 오류가 발생하여도 이전 버전이 남아있기에 롤백이 용이하다.


