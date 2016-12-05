### language model
- 문장의 확률, 단어 열의 확률 -> 모집합이 무한대인데? -> n-Gram Language Model (n-1 개의 이전 단어 열을 이용하여 다음 단어를 예측하는 방법)
- RNN(r…. nearal network) language model 다음 단어를 예측하면서 재귀적으로 네트워크에 넣음.
  - data sparseness의 문제
  - vanishing gradent 문제 (웨이트가 1보다 작게 되면.... 0으로 수렴하여 희석되는 문제) -> LSTM (long short term memory)로 완화시킴.
  - exploding problem -> Clipping gradient로 해결

### NMT 개발
LSTM-ML? -> NMT?!

#### 어떤 단계로 바꿔나가야 할까?
- 1단계 입력 문장 재생성 하기
- 2단계. small parallel corpus로 NMT 만들기 (한국어 -> 영어)
- 3단계. 대용량 corpus 처리할 수 있도록 성능 튜닝

#### 이렇게 해서 탄생한 N2MT (Naver Neural Machine Translation) 
- [여기](http://labspace.naver.com/nmt/) 서 테스트 가능
- 기존의 통계적 방법에 비해 비문 생성이 거의 없고, 정확도가 높아졌으나, 번역결과가 틀릴 땐 아예 딴 소리를 하는 경우가 있음.. 

### 소감 (speaker의)
- 누구나 machine learning을 시작할 수 있다. 
- 단, 꼼꼼해야 하고 인내심이 필요하다. 에러를 잡기 힘들기 때문에 그냥 돌려보고 디버깅할 생각하면 안됨! 그리고 하나 고치면 결과 보는데 오랜 세월이...
- 팀에선 모두가 다 하나의 machine learning skill을 연마하는 것보다 다양한 주특기를 갖고 있어야 더 강력한 팀이 되는 것 같다.