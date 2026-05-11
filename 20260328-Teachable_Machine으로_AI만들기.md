# Activity 2.포켓몬 AI 만들기

https://teachablemachine.withgoogle.com/models/GJt4uz_CX/

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/cec82e17-2b59-40d9-85d2-c8c9532c3646" />

불 포켓몬:학습에 사용된 포켓몬의 진화 모습의 경우, 제대로 판단. 다만 주 색이 학습에 사용된 포켓몬과 다르거나 생김새가 둥글둥글한 포켓몬의 경우, 다른 타입의 포켓몬으로 분류하기도 함.

불 포켓몬의 정답률:46%

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/d7b52e07-4be9-4bb8-9ee6-39184524c40f" />

풀 포켓몬:학습에 사용된 포켓몬의 진화된 모습은 제대로 판단함. 식물의 특징인 잎을 가지고 있으면 거의 제대로 판단함. 다만, 몸의 주 색이 학습에 사용한 물 타입처럼 파란색이 많으면 물 타입으로 불 타입 포켓몬처럼 붉은 색이 많은 경우에는 불 포켓몬으로 판단.

풀 포켓몬의 정답률:62%

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6fea1768-86d5-4133-9301-431b1e60cac8" />


물 포켓몬:학습에 사용된 포켓몬이 진화한 모습은 제대로 판단하였음. 다만, 몸에 가시같은 것이 나있거나 몸 색이 학습에 사용한 불 포켓몬과 비슷할 경우, 불 포켓몬으로 판단하기도 함.

물 포켓몬의 정답률:69%

## AI가 어떻게 판단했을까?

불 포켓몬:세 종류의 포켓몬에서 공통으로 발견된 불꽃의 이글거리는 모습, 학습한 포켓몬의 몸을 이루는 비슷한 색상인지 판단.

물 포켓몬:학습한 포켓몬의 특징인 몸의 색이 대부분 파란색인가 또는 그와 가까운 색인가, 몸체가 둥글게 생겼는가를 두고 판단.

풀 포켓몬:학습에 사용한 포켓몬이 초록색인 것처럼 몸이 주로 초록색으로 이루어져 있는가, 몸에 잎 같은 것이 달려있는가를 두고 판단.

공통 기준:학습에 사용된 포켓몬과 얼마나 비슷하게 생겼는가.

# Activity 3.과일 분류 AI 만들기

https://teachablemachine.withgoogle.com/models/0MlrL-OKj/

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/8ea018cd-4a11-4c94-9e90-c355130d0388" />

사과:실험용으로 사용한 이미지 전원 정답

사과 정답률:100%

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/82647e61-98ee-4363-9fce-304bf4a0c091" />

바나나:실험용으로 사용한 이미지를 한 개 제외 전원 정답

바나나 정답률:83%

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/0567a284-3b12-4e1c-af05-65740ffb9cc5" />

오렌지:실험용으로 사용한 이미지 전원 정답

오렌지 정답률:100%

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/c182e816-e4b2-492e-b4c6-eac320e11081" />

귤, 레몬 이미지로 실험:귤 이미지와 레몬 이미지 모두 오렌지로 판단

# Activity 4. AI 성능 개선하기

AI가 판단을 잘 못 맞추는 경우:풀 타입 포켓몬을 물 타입 포켓몬으로 판단하거나 물 타입 포켓몬을 풀 타입 포켓몬으로 판단 

개선된 AI:https://teachablemachine.withgoogle.com/models/UQiGM984l/

개선 후:불꽃 타입 포켓몬은 하나를 제외 전부 맞춤. 다만 오류는 여전히 존재.

오류 개선이 안 되는 이유:학습에 사용한 포켓몬들이 타입에 상관없이 생김새가 매우 다양하기 때문에 생김새로 분류하는 것은 어려움. 

# Activity 5. 발표 및 토론

## 만든 AI
포켓몬 타입 분류 AI, 과일 분류 AI

## 정확도

포켓몬 타입 분류 AI:오류가 나는 경우가 많았음. 정확도가 낮음.

과일 분류 AI:오류가 나는 경우가 거의 없었음. 정확도가 매우 높음.

## AI가 틀린 경우

포켓몬 타입 분류 AI:풀 타입 포켓몬이 물 타입 포켓몬처럼 몸의 주 색깔이 파란색일 때

과일 분류 AI:바나나 중 하얀 부분만 존재하는 사진의 경우, 오렌지로 분류함.

## 이 AI가 지도학습인 이유

데이터를 종류에 따라 분류하는 것이 사람의 역할이기 때문입니다. 

## 포켓몬AI가 과일AI보다 정확했다면 왜 그럴까? 

포켓몬 AI가 과일 AI보다 더 다양한 사진을 학습했기 때문일 거라고 생각합니다.

## 실제 마트에서 과일 분류 AI를 만들려면?

실제 마트에서 과일 분류 AI를 만들기 위해서는 하나의 과일이 다양한 환경, 이를 테면 비닐봉지에 담겨 있거나 조명을 받는 사진 등이 필요하고 데이터를 품목만이 아닌 세부 품종과 상태까지 구분할 필요가 있고 이미지 학습 모델로 학습시키고 소형 PC와 카메라를 연동하는 방법으로 과일 분류 AI를 만들 수 있습니다.    
