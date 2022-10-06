# BentoML
BentoML은 Data science팀이 model을 학습하고 DevOps팀과의 협업을 위한 툴과 API를 제공한다.   
이를 통해 DevOps팀은 Data science팀과 함께 원활히 작업하고 보다 쉽게 모델 서빙을 할 수 있다.   
**주의 사항 : BentoML은 python 3.6 이상을 지원한다!**   
- 주요 기능
  - Online serving(API로 만드는 것), Batch serving(Offline serving) 및 API 제공
  - 웹 UI 및 API를 통한 모델 및 배포 프로세스를 관리
  - 모듈 식의 설계로 인프라에 맞게 도구를 조정
  - 높은 성능 : Flask 기반 모델보다 100배의 처리량을 가지고, Adaptive Micro Bathcing 메커니즘을 활용한다.
  - DevOps의 Best Practices 적용
  - 모델 관리를 위한 웹 대시보드 존재
  - **Programming으로 접근 가능 -> Python Script로 작성해서 Airflow 등에서 실행 가능**
  - 지원하는 ML 프레임워크가 많음   
  <img src="https://user-images.githubusercontent.com/66052001/194232801-f66f8c27-e748-44b8-b7ba-354c3f012e63.png" width="40%" height="40%"></img>

- 구조(Architecture)
  - Bento : 머신러닝 모델이 패킹된 것 (일본의 도시락 요리)
  - Yatai : 머신러닝 모델을 관리해주는 도구 (일본식 포장마차로 타코야키, 오코노미야키 등을 판매하는 곳)
  - Pack : 머신러닝 모델을 저장하는 과정 (음식을 포장해서 Bento로 만드는 행위)
  - Bento에 들어갈 모델 Artifact 및 코드를 만들고 BentoML에게 Packing을 요청하면 Deploy를 자동으로 해준다.
  - Bento를 확인하고 싶으면 Yatai에 가서 패킹되거나 배달된 Bento를 확인할 수 있다.   
   
  - BentoService   
BentoML을 이용하여 모델의 추론 서비스(prediction services)를 빌딩하는 가장 기본적인 component.   
모델이 어떤 artifacts들로 구성되어 있는지, 어떤 환경이 준비되어야 하는지 등 모델의 prediction 실행을 위해 필요한 모든 내용을 요약하여 담고 있는 하나의 유닛을 가리킨다.
  - Model Artifacts   
Model의 종류에 따라 (예를 들어, Transformers 라이브러리로 개발되었는지, sklearn으로 개발되었는지) 최적화된 artifacts로 패키징할 수 있다. Model의 알멩이라고 할 수 있는 artifacts에는 대표적으로 model weight file, tokenizer 등이 포함된다.
  - API Functions and Adapters   
BentoService는 Python 스크립트에서 Class의 형식으로 구현되는데, 그 아래 predict 함수와 @api 데코레이터를 통해 API 객체를 선언할 수 있다.   
이렇게 선언한 API는 Adapters를 통해 입출력 형식, 배치 여부, 최대 사이즈, 최대 Latency 등 상세한 스펙 사항을 정의해줄 수 있으며, 입력 받은 데이터가 어떤 추론 로직을 거쳐야하는지에 대한 정의도 여기에 포함된다.
  - Model Management & Yatai   
Yatai라는 Model Management Component와의 연동을 공식적으로 지원한다.   
GitHub나 GitLab과 비슷하게 인공지능 모델의 저장소 역할을 하는 것이라고 이해하면 쉽다.   
  <img src="https://user-images.githubusercontent.com/66052001/194233509-2b6b7207-438e-4869-ae94-79974284fb1f.png" width="50%" height="50%"></img>