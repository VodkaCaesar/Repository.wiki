# 문제

![image](https://user-images.githubusercontent.com/121012311/209417749-937ad59d-8ee6-4788-b86a-daea57a1a945.png)

케라스, 텐서플로 등등 필요 라이브러리들을 import 한 뒤 saved_model 에 사전에 학습된 모델을 로드하려고 할 시, 해당셀이 실행중에서 완료로 넘어가지 않음





# 해결방법
이에 대한 원인은 GPU RAM 점유 문제일 것으로 예상됨
![image](https://user-images.githubusercontent.com/121012311/209417797-dbdc1150-90f1-4a86-847c-e8b79666e59f.png)

위와 같이 터미널에서 nvidia-smi 로 GPU RAM 점유 상황을 확인, 1번그래픽 카드에 메모리가 대부분 점유된 상황


![화면 캡처 2022-12-23 170535](https://user-images.githubusercontent.com/121005932/209297580-b095e677-afff-4b62-9d24-8f33febebee9.png)

1.from tensorflow.python.client import device_lib 
  device_lib.list_local_devices()                 //코드로 사용 가능 GPU를 확인할수있엇음

2.with tf.device('/device:GPU:1'):                //코드로 1번 GPU를 강제 사용하도록 지정하여 코드작동이 원활히 되도록 함. 
                                                    결과로 GPU 1번의 램 전체가 24564MB이나 사용량이 22721MB인 것을 확인,
                                                    추후 GPU 사용 시 문제가 생기면 램을 꼭 확인해보기로 함.


![화면 캡처 2022-12-23 170523](https://user-images.githubusercontent.com/121005932/209298795-5a00d604-2310-4bb4-9cbe-2593d3965836.png)

문제해결 이후, 맨위의 코드로 이전에 학습 완료한 학습 모델을 불러왔고, 위의 코드를 사용하여 학습된 모델로 도로 사진을 디텍트 함.

