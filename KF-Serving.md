# KF Serving
KFServing은 Kubernetes에서 serverless inference를 지원하고 TensorFlow, XGBoost, scikit-learn, PyTorch, ONNX와 같은 일반적인 머신러닝(ML) 프레임워크에 대해 고성능의 높은 추상화 인터페이스를 제공하고 프로덕션 모델을 해결한다.   
다만 아직 베타 버전이라 불안정하다.

- 주요 기능
  - 임의의 프레임워크에서 ML모델을 제공하기 위한 Kubernetes 커스텀 리소스 정의를 제공한다.
  - Auto scailing, networking, status check, GPU auto scailing, sanaria rollout과 같은 기능을 제공한다.   
  <img src="https://user-images.githubusercontent.com/66052001/194243916-bdd242e5-d1e8-41da-9e11-5cf1c10d19b8.png" width="60%" height="60%"></img>

