# 사용자의 맥주 취향 보여주기
### 테스트 기반
맥주 카테고리를 고를 수 있는 테스트 + 맥주를 고를 수 있는 테스트 (도수, 국가)
<br>
**참고자료**
<br>
![참고자료](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4d175af6-c8ce-48b4-a9ed-48575bc87a68/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210831%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210831T030330Z&X-Amz-Expires=86400&X-Amz-Signature=858d327a0d9ae0ee9eef7058a34f7efe023440be2a5fb91cd3cc354de5112d3d&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
<br>

→ 위 자료로 맥주 카테고리 결정<br>
→ 어느 나라로 여행가고 싶은지에 따라 아시아, 아시아 외부 국가 맥주로 나뉨 <br>
→ 몇 명이서 마시는지에 따라 제일 높은 도수, 중간 도수, 제일 낮은 도수의 맥주로 나뉨 <br>

<br><br>
# 사용자의 취향에 맞는 맥주 추천하기
### 각자 다른 맥주 취향을 가진 사용자들이 남긴 평점을 맥주 종류 별로 평균 계산
<br>
![평균맥주평점](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/1ec7576d-2f8d-4440-8405-a1796e47c939/Screen_Shot_2021-08-31_at_12.13.06_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210831%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210831T031323Z&X-Amz-Expires=86400&X-Amz-Signature=d724d00eb1507b36dfe050aac397688f4fe71405c412b1b590c8efc1f41c5a5a&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screen%2520Shot%25202021-08-31%2520at%252012.13.06%2520PM.png%22)
<br>

### 맥주 도감 작성시
ex) 취향이 **Bock** 인 사람이 **Lager** 맥주를 평가할 때<br>
→ Lager 맥주의 avgRate를 가지고 온다<br>
→ **avgRate["Bock"][0]** 은 Bock 취향의 사람이 Lager를 판단한 평균 평점, **avgRate["Bock"][1]** 은 Bock 취향의 사람이 Lager를 판단한 개수<br>
→ `avgRate["Bock"][0] = (( 원래 평균 평점 * 개수 ) + 이번에 들어온 평점 ) / ( 개수 + 1 )`<br>
→ `avgRate["Bock"][1] = 개수 + 1<br>`

### 맥주 도감 수정시
ex) 취향이 **Bock** 인 사람이 **Lager** 맥주 평가한 것을 수정할 때<br>
→ Lager 맥주의 avgRate를 가지고 온다<br>
→ `avgRate["Bock"][0] = (( 원래 평균 평점 * 개수 ) - 원래 평점 + 이번에 들어온 평점 ) / 개수`<br>
→ `avgRate["Bock"][1] = 개수<br>`

### 맥주 도감 삭제시
ex) 취향이 **Bock** 인 사람이 **Lager** 맥주 평가한 것을 삭제할 때<br>
→ Lager 맥주의 avgRate를 가지고 온다<br>
→ `avgRate["Bock"][0] = (( 원래 평균 평점 * 개수 ) - 원래 평점 ) / ( 개수 - 1 )`<br>
→ `avgRate["Bock"][1] = 개수 - 1<br>`


<br><br>
# 맥주 판매처 제보하기
Beer Schema에는 두 개의 장소 제보 리스트가 존재한다.<br>
- location_report: Array<Array<String>>: 제보받은 장소 (실제로 사용되지는 않음)
- location: Array<Array<String>>: 3번 이상 제보받은 장소 (실제로 사용됨)

### 장소 제보시
ex) 한 유저가 **칭다오** 맥주 구매한 곳을 **CU 홍대 학사점** 으로 등록하려고 할 때<br>
프론트에서 `장소 이름, 장소 주소, 장소 url, 장소 제보한 유저 id`를 보내준다<br>
→ 칭다오 맥주의 location 배열을 다 보며 이미 그 장소를 우리 사이트에서 사용중인지 검사한다<br>
&ensp;&ensp;→ (사용중이라면) 이미 제보된 장소라고 에러 메세지를 보낸다<br>
&ensp;&ensp;→ (사용중이지 않다면) location_report 배열을 다 보며 몇 번 제보된 내용인지 검사한다<br>
&ensp;&ensp;&ensp;&ensp;→ (이미 이 장소를 제보한 유저라면) 이미 이 장소를 제보했다는 에러 메세지를 보낸다<br>
&ensp;&ensp;&ensp;&ensp;→ (2번 이상 제보 되었다면) locaion_report 배열에 제보된 내용을 모두 지우고 location 배열로 옮긴다<br>
&ensp;&ensp;&ensp;&ensp;→ (2번 이상 제보되지 않았다면) location_report 배열에 제보된 장소를 넣는다<br>

<br><br>
# 맥주 및 해시태그 검색하기
Cloud DB(mongo atlas) 를 사용중이기 때문에 API 안에서 DB를 많이 접근할 수록 속도가 많이 느려진다.<br>
특히 자동완성 검색의 경우, 키보드가 눌릴 때마다 API를 사용하기 때문에 검색 속도가 매우 느려진다.<br>
<br>
<br>
<br>
<br>
<br>
<br> 

<br><br>
# 비밀번호 찾기

