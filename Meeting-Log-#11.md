# Contents
* Backlog 확인(Trello)
* 개발 현황 확인
* 다음 각자 개발할 부분 Backlog에서 정하기

# In Progress
### 3차 요구사항 Backlog 분류
* 멀티 플레이어 모드 추가
  * 시작메뉴 추가
  * Server / Client 선택
    * Server
      1. 게임 로비 화면
      2. 참가 가능한 빈 슬롯
      3. 방장 IP 표시
      4. 방 비밀번호(유무)
    * Client
      1. 접속 버튼
      2. IP 주소 입력
      3. 비밀번호 입력(있는 경우에만)
      4. 게임 로비 화면
      5. 참가 가능한 슬롯 없으면 오류 메시지
* 스토리 모드 플레이어 선택
  * 각각 객체로 구현 → 완료
* 업적 시스템 구현
  * 시작메뉴 추가
  * 게임 중간에 확인 가능
  * 게임 종료에도 기록 남아야함
  * 업적 달성시 달성 창 표시
  * 실시간 기록에 반영
  * 종류
    * 업적 화면 : 아이콘 / 이름 / 설명 / 달성여부 / 달성일자
    * 플레이 중 : 아이콘 / 이름
    * 필수 업적
      1. 싱글 플레이어 승리
      2. 스토리 모드 지역별 승리
      3. 싱글 플레이어 10턴안에 승리
      4. 기술카드 미사용으로 승리
      5. 다른 플레이어가 UNO를 선언한 뒤 승리
      6. 추가할 업적
        * 멀티 플레이어 승리
        * wild 카드 미사용 승리
        * 시간 판정 승으로 승리

* 리펙토링

# To Do
* 각자 기능 브랜치 나누어 개발
  * 노다빈 : 메인메뉴 버튼, 인게임 배경, 인게임 보드 구성
  * 김민제 : 메뉴, 설정화면
  * 홍영진 : 턴제 구현
  * 박동휘 : 카드 관련 구현

# Participants
* [Noh Da-Bin](https://github.com/nodb)
* [Timeshifts](https://github.com/Timeshifts)
* [KimximyaFan](https://github.com/KimximyaFan)
* [donggu-28](https://github.com/donggu-28)

# Date
2023.04.25