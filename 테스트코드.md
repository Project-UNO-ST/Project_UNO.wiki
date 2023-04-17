

# 소스코드
* [소스코드](https://github.com/Seoultech-Software-Engineering/Project_UNO/blob/main/src/test.py)


# 결과
### 확률에 따른 선택 구현
카드를 선택하는 함수에 같은 수의 숫자 카드와 기술 카드를 인자로 넘겨서 테스트를 진행합니다.
1000번 선택을 반복했을 때 기술 카드와 숫자카드의 비율이 600:400 과 유사하게 나와야 합니다.
![test1](https://user-images.githubusercontent.com/62371491/232522921-14f5c950-436b-4947-87a0-982491e2e8e9.png)

### 스토리모드 A
첫 분배 시 컴퓨터가 기술 카드를 50% 더 높은 확률로 받게 됩니다. 
컴퓨터가 기술카드를 조합하여 2장 이상의 카드를 한번에 내는 콤보를 사용합니다.

![test00](https://user-images.githubusercontent.com/62371491/232525323-bb06e203-99cc-4f03-b36d-c1dbae0a429c.png)

### 스토리모드 B
3명의 컴퓨터 플레이어와 대전하여, 첫 카드를 제외한 모든 카드가 같은 수만큼 플레이어들에게 분배됩니다.

![test3](https://user-images.githubusercontent.com/62371491/232524389-d74212ce-1d19-4f66-9922-6eb1a8d05e85.png)

### 스토리모드 C
2명의 컴퓨터 플레이어와 대전하여, 매 5턴마다 낼 수 있는 카드의 색상이 무작위로 변경됩니다.

![test4](https://user-images.githubusercontent.com/62371491/232524409-eecd1352-6bf1-4702-b22f-5dad36349f6e.png)

### 스토리모드 D
3명의 컴퓨터 플레이어와 대전하여, 매 20턴마다 플레이어들이 손에 든 카드가 서로 뒤바뀝니다.
![test5](https://user-images.githubusercontent.com/62371491/232524454-a421f964-0a2b-40a1-949c-a9d62f3b75d8.png)
