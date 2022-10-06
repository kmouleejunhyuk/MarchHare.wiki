# OCR Survey

***

### OCR 기술 동향
- NAVER
  - Clova AI의 [DEMO](https://clova.ai/ocr) : 영수증, 신용카드, 사업자 등록증, 고지서, 명함, 신분증
  - Model
    - Detection(U-Net 구조)   
      [paper](https://arxiv.org/pdf/1904.01941.pdf) [code](https://github.com/clovaai/CRAFT-pytorch)
    - Recognition(TPS + ResNet + BiLSTM + CTC)   
      [paper](https://arxiv.org/pdf/1904.01906.pdf) [code](https://github.com/clovaai/deep-text-recognition-benchmark)

- Kakao
  - Detection   
    <img src="https://user-images.githubusercontent.com/66052001/192945354-25f76316-0d09-4a24-adb3-d5614b36d866.png" width="60%" height="60%"></img>   
    ResNet과 같은 Feature Extractor를 통해 Word, Charactor의 Centerness, Offset, Regression을 각 Head에서 예측하고 이들을 조합하여 결과를 도출함   
    <img src="https://user-images.githubusercontent.com/66052001/192945374-b8e1e6bf-a902-47da-9aef-87484c433eee.png" width="60%" height="60%"></img>   
    Naver의 CRAFT와 학습 방식이 유사함   
    SynthText(dataset)를 이용하여 Weakly Supervised 학습을 진행함

  - Recognition   
    <img src="https://user-images.githubusercontent.com/66052001/192945387-b5841fb0-78c4-4025-9f69-95be46585cc3.png" width="60%" height="60%"></img>   
    ConvNet으로 Feature를 추출하고 Patch를 만들어서 Transformer에 입력함   
    <img src="https://user-images.githubusercontent.com/66052001/192945398-99deeedf-92fe-4f28-a3f5-0d76e428763c.png" width="60%" height="60%"></img>   
    다양한 loss를 이용해서 학습함   
    Supervised, Contrastive Learning, Semi-supervised Learning을 혼용함   

- Google   
  <img src="https://user-images.githubusercontent.com/66052001/192946672-8c742e90-0ce5-4c44-9b6d-adc82e88c3e3.png" width="60%" height="60%"></img>   

- Meta(Facebook)   
  [DEMO](https://textvqa.org/textocr) [paper](https://arxiv.org/pdf/2003.12462.pdf)

- SOTA model
  - [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)   
    가장 잘 알려진 오픈소스 OCR Engine으로 22년 9월 현재 46.7k stars   
    100개가 넘는 언어와 35개 이상의 스크립트를 지원함   
    <img src="https://user-images.githubusercontent.com/66052001/192947191-c445e2b0-b834-4ca3-8f17-6ab34143d237.png" width="60%" height="60%"></img>   
    1. 입력 이미지를 Adaptive Thresholding으로 Gray-scale로 변환
    2. 글자의 연결 상태를 Image Processing 기반으로 파악
    3. 라인과 단어를 검출
    4. 단어별 인식(LSTM)
    5. 단어 사전과 인식 결과를 비교하며 Post Processing 진행
    6. 결과 도출

  - [EasyOCR](https://github.com/JaidedAI/EasyOCR)   
    메인 모델은 NAVER Clova-ai에서 공개한 모델들을 조합함   
    <img src="https://user-images.githubusercontent.com/66052001/192947760-7e77033f-2f9e-4b03-8e85-591104c475b7.png" width="60%" height="60%"></img>
    1. Pre-Process Image format -> Gray-scale로 변환
    2. CRAFT text detector를 사용하여 텍스트 출현 좌표 정보를 얻음(Polygon)
    3. Mid-process Polygon 좌표를 crop, transform해서 image list로 변환
    4. Recognition model(ResNet)으로 Feature를 추출하여 LSTM, CTC로 인식(NAVER Clova-ai의 Deep text recognition과 유사)
    5. Decoder Greedy, Beam Search, Word Beam Search 중 선택하여 사용
    6. Post Process Direction에 따라 결과를 도출

  - Papers With code
    - [Attention-OCR](https://github.com/vuducnghia/attention-ocr)
    - [im2latex](https://github.com/untrix/im2latex)

  - Libraries
    - [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
    - [MMOCR](https://github.com/open-mmlab/mmocr)

- 관련 Post-Processing 기술
  - TPS
  - Post-OCR Processing   

***

### OCR Dataset
- Data
  - Structured text(paper)
    - 인쇄체 & 필기체
    - LaTeX
  - Unstructred text
    - 야외를 포함한 일반 이미지
    - General 환경에서 촬영된 이미지
- English
  - Training set
    - [MJSynth](https://www.robots.ox.ac.uk/~vgg/data/text/)
    - [SynthText](https://www.robots.ox.ac.uk/~vgg/data/scenetext/)
    - [TextVQA](https://textvqa.org/)
  - Evaluation set
    - [IIIT](http://cvit.iiit.ac.in/projects/SceneTextUnderstanding/IIIT5K.html)
    - [Street View Text](http://www.iapr-tc11.org/mediawiki/index.php/The_Street_View_Text_Dataset)
    - [IC03](http://www.iapr-tc11.org/mediawiki/index.php/ICDAR_2003_Robust_Reading_Competitions)
    - [IC13](https://rrc.cvc.uab.es/?ch=2)
    - [IC15](https://rrc.cvc.uab.es/?ch=4)
    - [CUTE](http://cs-chan.com/downloads_CUTE80_dataset.html)
- 한글
  - 학습셋
    - [SynthText](https://github.com/youngkyung/SynthText_kr)
  - 검증셋
    - [한국어 글자체 이미지 - Text in the Wild](https://github.com/youngkyung/SynthText_kr)
  - Ai-hub
    - [한국어 글자체 이미지](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=81)
    - [상표 이미지 및 텍스트](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=63)
    - [음식 이미지 및 영양정보 텍스트](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=74)
    - [수식, 도형, 낙서기호 OCR(Formula, Shape, Scribble Symbol OCR)](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=479)
    - [고서 한자 인식 OCR 데이터](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=603)
    - [대용량 손글씨 OCR 데이터](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=605)
    - [금융업 특화 문서 OCR](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=632)
    - [의약품, 화장품 패키징 OCR](https://www.aihub.or.kr/aihubdata/data/view.do?currMenu=115&topMenu=100&aihubDataSe=realm&dataSetSn=633)
