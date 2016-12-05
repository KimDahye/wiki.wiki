## 포토 요약
### background
- CNN 기반 모델 사용
- Beg of Words, TF-IDF, ....

### 문제는?
한개의 제목, n개의 이미지, n개의 문장 => 이미지와 연관된 1개의 문장 -> 이 문장중 k개의 단어, -> 문장에 포함되지 않은 tag 부여

### 품질 개선
####deep learning 주요 4가지 모델
1. Document parser
  - distance matrix?! // html semantic distance (이미지와의 실제 위치, document 위치, 의미상의 위치)
  - weekly meta info

2.meta text refiner (image annotationing)
  - unspervised learning 기반

3. Deep image tagger
  - supervised learning 기반
  - 문제점... 초고층 건축 -> 부동산 관련 광고 텍스트가 뽑히네 ㅠㅠ

4. External Input
  - (사람의 힘을 이용해서 정담 데이터를 만드는 일 => training data 구축 및 활용)

### 사용자 인터페이스 개선
1. 포토요약 photo digest
이미지 검색 결과를 주제별로 구성하여 제공
  - classify (VGGNet16의 FC7 layer 추출 deep feature 사용)
  - clustering (agglomerative clustering 적용)
  - Annotationining (자체 처리기, 통계 분석툴 사용)
  - ex) 식당 => 다출처 우선 / 미용실은 시술사진 우선 / 명소는 대표이미지 유사도 우선 (class마다 우선순위를 다르게 매겨 놓았음)

## 이미지 타임라인
- 개인적인 욕심에서 시작함 (deep learning 을 해보고 싶고, 연예인 사진을 더 잘 보고 싶은 니즈!)

### 사람이미지와 식당 이미지의 차이
- 사람 이미지는 타임라인으로 이벤트별로 묶어 보여주자.

### 과정
1. event detection (사회적인 사건)
  - 시상식 행사, 공항 패션, 화보 (열애설 사진은 의미 없는 데이터라고 판단. 시간 장소 확실 한 것!)
  - 서로 다른 어휘, 기자님들의 실수 (noise)
  - 1) 데이터 전처리 // 누가 언제 어디서 (네이버 형태소 분석기 사용)
  - 2) BagOfWords로 메타 데이터, 본문에서 distance vector 추출  => 다시 학습시키고..!
  - 3) 왜 텍스트만 사용했지? Doc2Vec Feature (같은 이벤트 -> 같은 공간에 사상되겠지?) // 성능이 그리 좋지 않았다. 이유: 문장이 짧고, 이벤트가 같아도 기사의 목적이 다른 경우가 많아서. // []
  - 4) Visual Feature (비슷한 옷차림과 헤어스타일로) // 이것도 그렇게 성공적이지 않았음. 시상식은 남자들 다 턱시도... => text로 하지못한 outlier 정리하는데 사용하고 있음.

2. visual summarization (어떻게 예쁘게 보여줄 것인가)
  - visual feature 사용 (AlexNet FC7 feature using caffe) -> 임의의 k로 K-means clustering -> 여기서 재 정리 
  - => 이렇게 보여지면 정리는 되는데 중복, 지루해짐...
  - => 어디까지 보여줄 것인가?! ranking!
  - => cluster간 ranking, cluster 내 정리
  - 그리고 event 설명문 찾아야 함!
    - 날짜, 설명문, 이미지들

마치면서.. 서비스를 하기 위해선, 다양한 기술을 적용해보는 것도 좋지만, 안정적인 기술과 그것을 어떻게 활용하는지가 중요했다.