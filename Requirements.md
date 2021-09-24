
## 일반결제 API
### Features
- 주문 페이지에 아임포트 라이브러리 추가(Client)
- 결제 요청하기 (Client)

- 결제 정보 전달 (Client)

- 결제 정보 검증 및 저장 (server)
  - 결제번호, 주문번호 추출
  - 결제 정보 조회
  - 결제 정보 검증 후 저장

- 결제 응답 처리(Client)

- 웹훅을 이용하여 알림 설정(server)

## 정기결제 API
### Features

- 카드 등록 및 빌링키 발급
  - REST API
    - 카드 정보 입력 받기 (Client)
    - 카드 정보 추출하기 (Server)
    - 발급 요청 및 응답 처리 (Server)

  - 일반 결제창
    - 발급 요청하기 (Client)
    - 발급 응답 처리 (Client & Server)

- 결제 요청(Server)

- 결제 예약 (Server)
  - 예약 등록
  - 결제 결과 저장

- 반복 결제 구현(Server)


## 결제취소 API
### Features

- 환불 요청 (Client)

- 결제 정보 조회 (Server)

- 아임포트 서버에 환불 요청 (Server)

- 가상계좌 환불 (Server)

- 환불 결과 저장 (Server)

- 환불 응답 처리 (Client)