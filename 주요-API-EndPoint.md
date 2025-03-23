#### 할인 도메인 (Discount Domain)

| API Endpoint           | HTTP Method | Description            |
|------------------------|-------------|------------------------|
| `/deals`               | GET         | 전체 할인 이벤트 목록 조회        |
| `/deals/{dealId}`      | GET         | 특정 할인 이벤트 상세 정보 조회     |
| `/deals`               | POST        | 새로운 할인 이벤트 생성 (관리자 전용) |
| `/deals/{dealId}`      | PUT         | 할인 이벤트 정보 수정 (관리자 전용)  |
| `/deals/{dealId}`      | DELETE      | 할인 이벤트 삭제 (관리자 전용)     |
| `/deals/{dealId}/join` | POST        | 사용자 할인 이벤트 참여 요청       |

<br>

#### 재고 도메인 (Inventory Domain)

| API Endpoint                    | HTTP Method | Description              |
|---------------------------------|-------------|--------------------------|
| `/inventory/{productId}`        | GET         | 상품의 실시간 재고 조회            |
| `/inventory/{productId}`        | PUT         | 재고 수량 업데이트 (주문, 반품 등 반영) |

<br>

#### 판매자 도메인 (Seller Domain)

| API Endpoint                 | HTTP Method | Description        |
|------------------------------|-------------|--------------------|
| `/vendors`                   | GET         | 전체 판매자 목록 조회       |
| `/vendors/{vendorId}`        | GET         | 특정 판매자 상세 정보 조회    |
| `/vendors`                   | POST        | 신규 판매자 등록 (관리자 전용) |
| `/vendors/{vendorId}`        | PUT         | 판매자 정보 수정 (관리자 전용) |
| `/vendors/{vendorId}`        | DELETE      | 판매자 삭제 (관리자 전용)    |
| `/vendors/{vendorId}/orders` | GET         | 판매자별 주문 처리 현황 조회   |

<br>

#### 유저 도메인 (User Domain)

| API Endpoint           | HTTP Method | Description           |
|------------------------|-------------|-----------------------|
| `/users`               | GET         | 전체 사용자 목록 조회 (관리자 전용) |
| `/users/{userId}`      | GET         | 특정 사용자 프로필 조회         |
| `/users`               | POST        | 사용자 회원가입              |
| `/users/{userId}`      | PUT         | 사용자 정보 수정             |
| `/users/{userId}`      | DELETE      | 사용자 계정 삭제             |
| `/auth/login`          | POST        | 사용자 로그인               |
| `/auth/logout`         | POST        | 사용자 로그아웃              |
| `/auth/password-reset` | POST        | 비밀번호 재설정 요청           |

<br>

#### 결제 도메인 (Payment Domain)

| API Endpoint                   | HTTP Method | Description           |
|--------------------------------|-------------|-----------------------|
| `/payments`                    | POST        | 결제 처리 요청 (주문 결제 및 승인) |
| `/payments/{paymentId}`        | GET         | 특정 결제 상세 정보 조회        |
| `/payments/{paymentId}/refund` | POST        | 결제 취소/환불 요청           |

<br>

#### 주문 도메인 (Order Domain)

| API Endpoint        | HTTP Method | Description                       |
|---------------------|-------------|-----------------------------------|
| `/orders`           | GET         | 전체 주문 목록 조회 (관리자 전용 또는 사용자 주문 내역) |
| `/orders/{orderId}` | GET         | 특정 주문 상세 정보 조회                    |
| `/orders`           | POST        | 새로운 주문 생성                         |
| `/orders/{orderId}` | PUT         | 주문 상태 업데이트 (예: 배송 중, 완료 등)        |
| `/orders/{orderId}` | DELETE      | 주문 취소 요청                          |