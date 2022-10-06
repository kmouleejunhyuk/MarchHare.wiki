# Cortex
AWS에서 만든 Serverless container tool이며 MLOps와 model serving 기능도 존재한다.   
AWS의 제품과 강력한 연계로 보다 쉬운 환경을 제공한다.

- 주요 기능
  - TensorFlow, PyTorch 및 Keras를 포함한 모든 Python 기반 기계 학습 프레임워크에 배포 가능
  - 프로덕션 워크로드의 증가 및 감소를 관리하는데 도움이 되도록 예측 API를 자동으로 확장
  - 인프라를 관리하지 않고 컨테이너 배포, 관리 및 확장
  - Request에 대해 실시간 응답
  **- Request를 비동기로 처리하고 request queue 크기에 따라 autoscailing 한다.**
  - 각 워크로드에 필요한 만큼의 CPU, GPU 및 메모리를 할당
  - 지속적으로 모델을 재학습 및 평가하며, Cortex를 사용해 팀 전체에서 신속한 개발이 가능   
  <img src="https://user-images.githubusercontent.com/66052001/194243216-6732300d-4287-4a6a-a2fb-5e4e67e6e851.png" width="60%" height="60%"></img>
