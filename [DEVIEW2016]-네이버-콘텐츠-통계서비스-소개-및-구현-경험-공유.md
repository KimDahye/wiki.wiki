소개 링크: https://deview.kr/2016/schedule#session/151


### 통계 시스템 개선 배경
- 사용자 설문조사를 통해 개선점을 모아봄 -> 실시간 통계, 게시글별 통계
- but, 오래된 레거시 시스템. 그리고 대부분 배치 작업들을 위한 것이었음. 빅데이터 오픈 플랫폼으로 뭘 써야 할까? (경험의 부재)
-> 블로그, 포스트, 폴라에 적용됨. 그리고 카페에서도 내년초에 적용 예정

### 전체 흐름
- 로그 수집 -> 통계 결과 계산 -> (계산 방식은 DB sql 문!) -> 배치와 실시간은 다르다 // group by 결과는 제공 시간 단위로 미리 계산! 그러나 실시간은 바로 해야지.

### 플랫폼 + 전체 구조
- lambda architecture (2013, twitter) // 빅데이터 기반 리얼 타임/ 배치 데이터 설계 방법론

### 시스템 안정화를 위한 고민들.
#### 리얼 타임
* 로그 유실, 로그 중복 없이 실시간으로 처리. (exactly once)
  - 전체적으로만 exactly once 구현… (중간엔 at least once. 유실만 없게)
  - sincedb (input 파일의 offset 관리. logstash가 재시작하더라도 offset 이후부터 읽기 시작함) -> 카프카 분산큐에 전송
  - 카프카 acks 옵션을 all 설정, retries 옵션 설정.
  - 카프카 데이터를 배치와 리얼타임으로 전달하는 역할로 storm 플랫폼 사용했었는데 -> 로그 유실 발생, anchoring 도입 후 유실 횟수 줄었으나, 알 수 없는 문제로 소량의 로그 유실 있었음. -> spark streaming 의 사용성이 더 좋다 판단되어 storm을 버리고 spark 로 결정!
  - zookeeper로 spark의 offset 저장하도록 자체 구축.

#### 분산/병렬 처리
* pipeline = input + filter + output // filter thread 개수가 deafult가 1이므로 따로 설정해줘야 함.
* kafka
  - message_id를 명확하게 지정해야 default hash 이용해 균등하게 메시지 전송
* spark streaming
  - worker 수 설정 (원하는 처리량이 나올 때까지 수를 증가시키면 됨) -> repartition 단계가 필요할 수 있음. but 숨은 cost는 repartition 비용!
  - cpu 작업과 io 작업의 차이 // cpu 작업은 워커 늘릴 수록 throughput 증가하지만, io 작업은 아니지.
* 엘라스틱 서치// 샤드 개수가 많아질수록 장단점이 있음..

#### 배치 처리
- 익숙했던 M/R (map reduce) 쓰다가 -> Spark SQL 간단하고 직관적으로 (쉽게) 구할 수 있더라! + REPL 인터페이스가 바로바로 결과를 호환하여 뽑아낼 수 있었다.
- but 난관(재방문율과 같은 복잡한 쿼리!)! 그럼에도 도 SQL로도 잘 풀어낼 수 있었다.
- ES vs  Parquet // 배치처리는 Parquet형태가 더 적합하다 why i/o 부가 비용이 더 적음.

#### 서비스 쿼리 처리
* 빠른 응답 속도
  - 라우팅 적용하면 질의를 1개 샤드에서만 처리.
  - 특정 사용자의 경우에는 로그가 적기 때문에 -> 이 양에 따라 라우팅 여부를 결정
  - 검색용 필드 추가 (물론 많이 쓰이는 필드에 대해서)
  - 또 로그량이 적을 경우엔 execution_hint를 ordinal 사용하지 말고, map 방식 (string에 직접 aggregation 하는 것) 사용하는 게 좋더라. (그래프 첨부됨)
  - 엘라스틱 서치... JVM Heap usage .... -> full GC 발생했더라. -> 이횟수를 어떻게 줄일까! survivor 영역을 늘려보자. 줄여지긴 했음. -> 월간 배치 작업정도면 -> 시스템을 아예 rolling restart 해버림. (단순하지만 효과는 확실함)
  - 배치 결과는 긴 시간 캐시/ 리얼타임은 짧은 시간 캐시
  - nbase-arc(메모리 db)  사용

#### 운영
* 확장성, 가용성,
  - data balancing. 엘라스틱 서치는 서버 투입하면 자동적으로 분산시켜줌. kafka + hdfs 는 수동분산화. (장단점 파악하여 골라야 함)
  - 플랫폼별 특성을 확인하여 확장성, 가용성 늘려가면 된다.
* 통합 모니터링