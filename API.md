---

### 1. **잔액 충전 API**

- **Endpoint**: `POST /api/v1/balance/charge`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "string",
          "amount": "double"
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "status": "SUCCESS",
          "newBalance": "double"
        }
        
        ```
        
    - 실패: `400 Bad Request`
        
        ```json
        {
          "error": "INVALID_AMOUNT",
          "message": "충전 금액이 유효하지 않습니다."
        }
        
        ```
        
    - 실패: `403 Forbidden`
        
        ```json
        {
          "error": "BALANCE_LIMIT_EXCEEDED",
          "message": "잔액이 한도를 초과하였습니다."
        }
        
        ```
        
- **Error**:
    - `400 Bad Request` Invalid amount
    - `403 Forbidden` Balance limit exceeded

---

### 2. **쿠폰 발급 API**

- **Endpoint**: `POST /api/v1/coupons/assign`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "string",
          "couponId": "int"
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "status": "SUCCESS",
          "couponId": "int",
          "userId": "string"
        }
        
        ```
        
    - 실패: `409 Conflict`
        
        ```json
        {
          "error": "COUPON_NOT_FOUND",
          "message": "해당 쿠폰이 존재하지 않습니다."
        }
        
        ```
        
- **Error**:
    - `409 Conflict` Coupon not found

---

### 3. **상품 조회 API**

- **Endpoint**: `GET /api/v1/products`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "products": [
            {
              "id": "int",
              "name": "string",
              "price": "double",
              "stock": "int"
            }
          ]
        }
        
        ```
        
    - 실패: `500 Internal Server Error`
        
        ```json
        {
          "error": "INTERNAL_ERROR",
          "message": "서버 내부 오류입니다."
        }
        
        ```
        
- **Error**:
    - `500 Internal Server Error` Internal server error

---

### 4. **상위 5개 상품 조회 API**

- **Endpoint**: `GET /api/v1/products/top5`
- **Request**: 없음
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "products": [
            {
              "id": "int",
              "name": "string",
              "price": "double",
              "totalQuantitySold": "int"
            }
          ]
        }
        
        ```
        
    - 실패: `500 Internal Server Error`
        
        ```json
        {
          "error": "INTERNAL_ERROR",
          "message": "서버 내부 오류입니다."
        }
        
        ```
        
- **Error**:
    - `500 Internal Server Error` Internal server error

---

### 5. **장바구니 추가 API**

- **Endpoint**: `POST /api/v1/cart/add`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "string",
          "productId": "int",
          "amount": "int"
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "status": "SUCCESS",
          "cartItemId": "int"
        }
        
        ```
        
    - 실패: `422 Unprocessable Entity`
        
        ```json
        {
          "error": "OUT_OF_STOCK",
          "message": "재고가 부족합니다."
        }
        
        ```
        
- **Error**:
    - `422 Unprocessable Entity` Out of stock

---

### 6. **주문 생성 API**

- **Endpoint**: `POST /api/v1/orders`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "string",
          "cartItems": [
            {
              "cartItemId": "int",
              "amount": "int"
            }
          ]
        }
        
        ```
        
- **Response**:
    - 성공: `201 Created`
        
        ```json
        {
          "status": "SUCCESS",
          "orderId": "int"
        }
        
        ```
        
    - 실패: `422 Unprocessable Entity`
        
        ```json
        {
          "error": "OUT_OF_STOCK",
          "message": "주문 내 일부 상품의 재고가 부족합니다."
        }
        
        ```
        
- **Error**:
    - `422 Unprocessable Entity` Out of stock

---

### 7. **쿠폰 적용 API**

- **Endpoint**: `POST /api/v1/orders/{orderId}/apply-coupon`
- **Request**:
    - Path: `{orderId}`
    - Body:
        
        ```json
        {
          "couponId": "int"
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "status": "SUCCESS",
          "discountAmount": "double",
          "finalAmount": "double"
        }
        
        ```
        
    - 실패: `422 Unprocessable Entity`
        
        ```json
        {
          "error": "INVALID_COUPON",
          "message": "쿠폰이 유효하지 않습니다."
        }
        
        ```
        
- **Error**:
    - `422 Unprocessable Entity` Invalid coupon

---

### 8. **결제 API**

- **Endpoint**: `POST /api/v1/orders/{orderId}/pay`
- **Request**:
    - Path: `{orderId}`
    - Body:
        
        ```json
        {
          "userId": "string",
          "paymentAmount": "double"
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
          "status": "SUCCESS",
          "orderId": "int"
        }
        
        ```
        
    - 실패: `402 Payment Required`
        
        ```json
        {
          "error": "INSUFFICIENT_FUNDS",
          "message": "잔액이 부족합니다."
        }
        
        ```
        
- **Error**:
    - `402 Payment Required` Insufficient funds