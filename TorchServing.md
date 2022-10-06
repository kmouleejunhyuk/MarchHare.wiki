# TorchServe
Facebook에서 PyTorch를 사용하여 하루에 수백조의 inference를 실행한 노하우를 기반으로 TorchServe를 출시함
커스텀 코드를 작성하지 않고도 훈련된 PyTorch 모델을 규모에 맞게 손쉽게 배포할 수 있는 오픈 소스 프레임워크로 짧은 지연 시간으로 가벼운 서비스를 제공하므로 고성능 추론을 위해 모델을 배포할 수 있다.   
- 장점   
  - TorchServe는 서버만 java일 뿐 기본적으로 파이썬으로 전처리부터 추론 로직, 후처리까지 다 실행시키기 때문에 모든 operation이 tensorflow op로만 짜야하는 tensorflow serving보다 훨씬 유연한 로직을 짤 수 있다.   
  - 공통된 Docker 이미지 하나에 모델 파일(+경우에 따라 config 파일)만 바꿔서 모델을 Serving할 수 있다. 모델 서빙로직을 MAR파일 하나로 만들 수 있다는 점과 웹이나 s3 같은 곳에 있는 모델 파일을 바로 불러올 수 있다는 점이 장점이다.   
  - Management API를 통해 실시간으로 모델을 추가하거나 정보를 확인할 수 있는 기능을 기본으로 제공한다.   

- 주요 기능
  - 모델 버전 관리(A/B 테스트)
  - 모니터링을 위한 Metric service/Logging 제공
  - 사용하기 쉬운 RESTful API 지원
   
- 구조(Architecture)   
  <img src="https://user-images.githubusercontent.com/66052001/194229497-23dd950c-3521-4419-8f2c-ab672178de53.png" width="60%" height="60%"></img>   
  <img src="https://user-images.githubusercontent.com/66052001/194226869-00b90771-8510-4e91-bbb9-9bcf9397a8d5.png" width="60%" height="60%"></img>
  - Front-end : TorchServe의 요청/응답을 처리하는 component. 서빙 component 부분은 클라이언트로부터 오는 요청/응답을 모두 처리하고 모델의 lifecycle을 관리한다.
  - Worker process : 모델에 대한 inference를 실행
  - Model : 여러 모델을 클라우드 스토리지 또는 로컬 호스트에서 로드
  - Plugin : TorchServe에 연동할 수 있는 사용자 지정 엔드 포인트 혹은 인증 기능들을 추가할 수 있다.
  - Model Storage : 로드 가능한 모든 모델들이 존재하는 디렉토리   
   
- torch-model-archiver   
TorchServe는 **mar(Model Archive) 형식**을 사용해 모델을 배포하기 때문에, 우선 **torch-model-archiver**를 이용하여 모델을 압축해야 한다.   
torch-model-archiver Github는 CLI로 실행할 수 있다. torch-model-archiver의 중요한 Arguments는 다음과 같다.   
[참고](https://byeongjo-kim.tistory.com/13)