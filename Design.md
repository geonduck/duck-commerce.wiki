
[Milestone](https://www.notion.so/16bb66df2fa7805dbbc0ebdde34eae46?pvs=21)

---
# V15

---
## Flowchart
![diagram-export-2025 -1 -1 -오전-11_46_36](https://github.com/user-attachments/assets/e51501ea-fd11-496a-a8f0-27f34b03f86a)

---
## Sequence Diagram
![diagram-export-2025 -1 -1 -오후-6_20_46](https://github.com/user-attachments/assets/bf6e6b6d-53b8-44d5-b7d6-19286c6599a7)
![diagram-export-2025 -1 -1 -오후-6_21_15](https://github.com/user-attachments/assets/48e554a9-5f18-4810-8446-2368c3c5e475)
![diagram-export-2025 -1 -1 -오후-6_21_35](https://github.com/user-attachments/assets/298dece7-32cd-4241-90f4-2f3107e1be57)
![diagram-export-2025 -1 -1 -오후-6_21_41](https://github.com/user-attachments/assets/5a7ccc6d-b62a-4fa6-80a4-af9fa1e24e89)
![diagram-export-2025 -1 -1 -오후-6_21_46](https://github.com/user-attachments/assets/d9bd7c16-ce75-4d5c-83cb-2b228867e1e9)
![diagram-export-2025 -1 -1 -오후-6_21_52](https://github.com/user-attachments/assets/1d576cd9-f71a-4f3a-9db6-8463019ecce4)
---
# ERD

---
![diagram-export-2025 -1 -1 -오후-6_25_31](https://github.com/user-attachments/assets/25ff645e-af36-4818-9694-946b894f4966)

```
Balance (잔액)

	balanceId: 잔액 ID
	userId: 사용자 ID
	amount: 잔액 금액
	lastUpdated: 마지막 업데이트 시각

BalanceHistory (잔액 이력)

	historyId: 이력 ID
	userId: 사용자 ID
	balanceId: 잔액 ID
	amountChanged: 변화한 금액
	balanceBefore: 이전 잔액
	balanceAfter: 이후 잔액
	status: 변화 상태 // 충전, 결제 등
	associatedOrderId: 결제 관련 주문 ID
	createdAt: 시간

Product (상품)

	productId: 상품 ID
	name: 상품 이름
	price: 상품 가격
	stock: 상품 재고
	createdAt: 상품 생성일
	updatedAt: 상품 수정일

Cart (장바구니)

	cartId: 장바구니 ID
	userId: 사용자 ID
	paymentId: 상품 ID
	amount: 수량
	createdAt: 생성일
	updatedAt: 수정일

OrderItem (주문 상품)

	orderId: 주문 ID
	cartId: 장바구니 ID
	userId: 사용자 ID
	paymentId: 상품 ID
	amount: 수량

Order (주문)

	orderId: 주문 ID
	userId: 사용자 ID
	totalAmount: 총 결제 금액
	discountAmount: 적용된 할인 금액
	finalAmount: 최종 결제 금액 (총 금액 - 할인)
	orderStatus: 주문 상태 (주문 중, 완료, 취소 등)
	createdAt: 주문 생성일
	updatedAt: 주문 상태 업데이트 시각

Payment (결제)

	paymentId: 결제 ID
	orderId: 주문 ID (Foreign Key)
	paymentAmount: 결제 금액
	paymentStatus: 결제 상태 (성공, 실패 등)
	createdAt: 결제 처리일
	updatedAt: 결제 상태 업데이트 시각

OrderHistory (주문 이력)

	historyId: 이력 ID
	orderId: 주문 ID
	userId: 사용자 ID
	statusBefore: OrderStatus // 이전 상태
	statusAfter: OrderStatus // 변경된 상태
	changedAt: LocalDateTime

Coupon (쿠폰)

	couponId: 쿠폰 ID
	name: 쿠폰 이름
	discountAmount: 할인 금액
	maxIssuance: 발급 수량
	createdAt: 쿠폰 발급일
	expiredAt: 쿠폰 만료일

CouponAssignment (쿠폰 발급 및 사용 정보)

	assignmentId: ID
	userId: 사용자 ID
	couponId: 쿠폰 ID
	status: 상태 (발급, 사용됨, 만료됨)
	associatedOrderId: 사용된 주문 ID
	issuedAt: 만료일
	usedAt: 사용일

ProductSalesSummary (상품 통계) -> view 사용 예정

	productId: 상품 ID
	name: 상품 이름
	totalQuantitySold: 누적 판매량
	lastUpdated: 마지막 업데이트 시각

ProductDailySales (날짜별 판매량)

	productId: 상품 ID
	date: 판매가 발생한 날짜
	dailyQuantitySold: 해당 날짜의 판매량
	lastUpdated: 마지막 업데이트 시각
```

---
# API

## 충전 API

**Endpoint**

- `POST /balance/charge`
- **Method**: POST
- **Description**: 사용자가 지정한 금액을 충전합니다.

**Request**

- **Body**:
    
    ```json
    json
    코드 복사
    {
      "userId": "string",
      "amount": "number"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "balance": {
        "userId": "string",
        "amount": "number",
        "lastUpdated": "datetime"
      },
      "history": {
        "historyId": "int",
        "amountChanged": "number",
        "balanceBefore": "number",
        "balanceAfter": "number",
        "status": "충전",
        "createdAt": "datetime"
      }
    }
    
    ```
    
- **Error (400 Bad Request)**: 충전 금액 유효하지 않음
    
    ```json
    json
    코드 복사
    {
      "error": "Invalid amount",
      "message": "충전 금액이 유효하지 않습니다."
    }
    
    ```
    
- **Error (403 Forbidden)**: 잔액 한도 초과
    
    ```json
    json
    코드 복사
    {
      "error": "Balance limit exceeded",
      "message": "잔액이 한도를 초과하였습니다."
    }
    
    ```
    

**Error Handling**

- Invalid amount (400 Bad Request)
- Balance limit exceeded (403 Forbidden)
- 기타 서버 에러 (500 Internal Server Error)

---

## 쿠폰 발급 API

**Endpoint**

- `POST /coupons/issue`
- **Method**: POST
- **Description**: 특정 사용자에게 쿠폰을 발급합니다.

**Request**

- **Body**:
    
    ```json
    json
    코드 복사
    {
      "userId": "string",
      "couponId": "int"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "coupon": {
        "couponId": "int",
        "name": "string",
        "discountAmount": "double",
        "issuedAt": "datetime"
      }
    }
    
    ```
    
- **Error (404 Not Found)**: 쿠폰이 존재하지 않음
    
    ```json
    json
    코드 복사
    {
      "error": "Coupon not found",
      "message": "해당 쿠폰이 존재하지 않습니다."
    }
    
    ```
    
- **Error (409 Conflict)**: 잔여 수량 없음
    
    ```json
    json
    코드 복사
    {
      "error": "Coupon out of stock",
      "message": "쿠폰 잔여 수량이 없습니다."
    }
    
    ```
    

**Error Handling**

- Coupon not found (404)
- Coupon out of stock (409)

---

## 상품 조회 API

**Endpoint**

- `GET /products`
- **Method**: GET
- **Description**: 상품 목록을 조회합니다.

**Request**

- **Query Parameters**:
    - `limit` (optional): 조회할 상품의 최대 개수 (default: 10)

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "products": [
        {
          "productId": "int",
          "name": "string",
          "price": "double",
          "stock": "int",
          "createdAt": "datetime",
          "updatedAt": "datetime"
        }
      ]
    }
    
    ```
    

---

## 장바구니 추가 API

**Endpoint**

- `POST /cart/add`
- **Method**: POST
- **Description**: 사용자가 장바구니에 상품을 추가합니다.

**Request**

- **Body**:
    
    ```json
    json
    코드 복사
    {
      "userId": "string",
      "productId": "int",
      "amount": "int"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "cartItem": {
        "cartId": "int",
        "productId": "int",
        "amount": "int",
        "createdAt": "datetime"
      }
    }
    
    ```
    
- **Error (404 Not Found)**: 상품이 존재하지 않음
    
    ```json
    json
    코드 복사
    {
      "error": "Product not found",
      "message": "해당 상품이 존재하지 않습니다."
    }
    
    ```
    
- **Error (409 Conflict)**: 재고 부족
    
    ```json
    json
    코드 복사
    {
      "error": "Insufficient stock",
      "message": "해당 상품의 재고가 부족합니다."
    }
    
    ```
    

**Error Handling**

- Product not found (404)
- Insufficient stock (409)

---

## 주문 생성 API

**Endpoint**

- `POST /orders/create`
- **Method**: POST
- **Description**: 사용자의 주문을 생성합니다.

**Request**

- **Body**:
    
    ```json
    json
    코드 복사
    {
      "userId": "string",
      "cartItems": [
        {
          "cartId": "int",
          "productId": "int",
          "amount": "int"
        }
      ],
      "couponId": "int"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "order": {
        "orderId": "int",
        "userId": "string",
        "totalAmount": "double",
        "discountAmount": "double",
        "finalAmount": "double",
        "createdAt": "datetime"
      }
    }
    
    ```
    
- **Error (409 Conflict)**: 재고 부족
    
    ```json
    json
    코드 복사
    {
      "error": "Insufficient stock",
      "message": "일부 상품의 재고가 부족합니다."
    }
    
    ```
    

**Error Handling**

- Insufficient stock (409)
- 기타 서버 에러 (500)

**Authorization**

- **Required**: 사용자 인증 필요 (Bearer Token)

---

## 결제 API

**Endpoint**

- `POST /payments/process`
- **Method**: POST
- **Description**: 사용자의 주문에 대해 결제를 처리합니다.

**Request**

- **Body**:
    
    ```json
    json
    코드 복사
    {
      "userId": "string",
      "orderId": "int",
      "paymentAmount": "double"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json
    json
    코드 복사
    {
      "status": "success",
      "payment": {
        "paymentId": "int",
        "orderId": "int",
        "paymentAmount": "double",
        "createdAt": "datetime"
      }
    }
    
    ```
    
- **Error (403 Forbidden)**: 잔액 부족
    
    ```json
    json
    코드 복사
    {
      "error": "Insufficient balance",
      "message": "잔액이 부족합니다."
    }
    
    ```
    

**Error Handling**

- Insufficient balance (403)

---

## 상위 5개 인기 상품 조회 API

- **Endpoint**: `GET /products/top-sales`
- **Request**:
    - Query Parameters: 없음
- **Response**:
    - Status Code: `200 OK`
    - Body (예시):
        
        ```json
        json
        코드 복사
        {
          "topProducts": [
            {
              "productId": 101,
              "name": "Product A",
              "totalQuantitySold": 150,
              "lastUpdated": "2025-01-01T12:34:56"
            },
            {
              "productId": 102,
              "name": "Product B",
              "totalQuantitySold": 120,
              "lastUpdated": "2025-01-01T12:34:56"
            }
          ]
        }
        
        ```
        
- **Error**:
    - `500 Internal Server Error`: 서버에서 문제가 발생한 경우.
    - `404 Not Found`: 최근 3일간 판매된 상품이 없을 경우.