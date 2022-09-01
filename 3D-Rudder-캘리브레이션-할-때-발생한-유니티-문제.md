
1. 러더 기울기 값을 UI Game화면에 표시하고 싶었음

![image](https://user-images.githubusercontent.com/39824209/187915039-f983c2af-dd5d-4451-a9e5-9d5c0e870481.png)

![image](https://user-images.githubusercontent.com/39824209/187915136-4069cf8c-85a8-426f-8cf2-b1de7a7ec099.png)

1) 기대했던 효과: 실행 시 forward_min 값이 string으로 변해서 표시될 줄 알았음.
2) 예상과 달랐던 현상: 실행해도 "Forward min 값"만 표시 됨.
3) 해결 방법: "Forward min 값" 따로, forward_min 값 따로 text로 두고 표시하면 됨.
 

2. 스크립트 간 변수 이동하고 싶었음 

![image](https://user-images.githubusercontent.com/39824209/187933951-f290aab9-5619-4a31-a1c4-5503ba15d971.png)

1) 기대했던 효과: slider를 사용하는 보내는 스크립트에서 public static float 잘 써줬어서, 변수가 전달이 잘 될 줄 알았음.
2) 예상과 달랐던 현상: 업데이트가 안되고 0만 떴었음.
3) 해결 방법: slider는 값이 매번 바뀌므로, 받는 곳에서는 while문 안에 넣어줘야 함!