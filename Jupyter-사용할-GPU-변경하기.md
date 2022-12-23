
![화면 캡처 2022-12-23 170535](https://user-images.githubusercontent.com/121005932/209297580-b095e677-afff-4b62-9d24-8f33febebee9.png)
케라스,텐서플로 등등을 임포트하고 위의 코드를 실행하였는데 커널이 돌아가기만하고 결과가 나오지 않았습니다.

이에 대한 원인은 GPU랭 점유 문제일것으로 파악되니 우섭님이 GPU램을 확인해보라고 하셨습니다.



터미널을 켜서 nvidia-smi로 현재 GPU 사용량을 확인할 수 있엇습니다. 

서버에 GPU가 0,1,2,3번이 있엇는데 0번 GPU 램 사용량이 꽉찬 상태라 결과가 나오지 않는것이였습니다.

1.from tensorflow.python.client import device_lib 
  device_lib.list_local_devices()                 //코드로 사용 가능 GPU를 확인할수있엇으며, 

2.with tf.device('/device:GPU:1'):                //코드로 1번 GPU를 강제 사용하도록 지정하여 코드작동이 원활히 되도록 하였습니다. 
                                                    결과로 GPU 1번의 램 전체가 24564MB이나 사용량이 22721MB인 것을 알게되었고,
                                                    추후 GPU 사용 시 문제가 생기면 램을 꼭 확인해보기로 하였습니다.


![화면 캡처 2022-12-23 170523](https://user-images.githubusercontent.com/121005932/209298795-5a00d604-2310-4bb4-9cbe-2593d3965836.png)

문제해결 이후, 맨위의 코드로 이전에 학습 완료한 학습 모델을 불러왔고, 위의 코드를 사용하여 학습된 모델로 도로 사진을 디텍트하게 하였습니다.

