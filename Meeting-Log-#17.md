# Contents
* Backlog 확인(Trello)
* 각자 개발 현황 확인
* Pull Request 상호 확인
* 메인으로 Merge
* 다음 각자 개발할 부분 Backlog에서 정하기

# In Progress
* 제시된 안건들
  * 게임 시작 로직
  1. multi_lobby : 서버 게임 시작 버튼
  2. Multi_Start_Setting : start 함수
  3. Multi_Client : 메시지 보내기
  4. Multi_Start_Setting : 각자 메시지 받고 해당 내용 EVENT_START_MULTI 이벤트
  5. main : 메시지 내용대로 Multi_Single 생성
  6. Multi_Single : Multi_GameManager 생성

### 개발 진행 상황
**노다빈**
- [X] 멀티 플레이 로비창 플레이어 추가, 예외, 게임 시작

**김민제**
- [X] 커버리지 테스트 - 현재 30 → 60

**홍영진**
**박동휘**
- [X] 멀티플레이의 각 로컬 게임 매니저

### Merge 여부
* 모든 브랜치 main으로 Merge 완료

# To Do
* 각자 기능 브랜치 나누어 개발
  * 노다빈 : 멀티 플레이 로비창 플레이어 화면 표시
  * 김민제 : 커버리지 테스트 60
  * 홍영진 : 멀티 플레이 시작 구현
  * 박동휘 : 멀티 플레이 시작 구현

# Participants
* [Noh Da-Bin](https://github.com/nodb)
* [Timeshifts](https://github.com/Timeshifts)
* [KimximyaFan](https://github.com/KimximyaFan)
* [donggu-28](https://github.com/donggu-28)

# Date
2023.05.15