
# 충전 API

**Endpoint**

- `POST /balance/charge`
- **Method**: POST
- **Description**: 사용자가 지정한 금액을 충전합니다.

**Request**

- **Body**:
    
    ```json

    {
      "userId": "string",
      "amount": "number"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json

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

    {
      "error": "Invalid amount",
      "message": "충전 금액이 유효하지 않습니다."
    }
    
    ```
    
- **Error (403 Forbidden)**: 잔액 한도 초과
    
    ```json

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

# 쿠폰 발급 API

**Endpoint**

- `POST /coupons/issue`
- **Method**: POST
- **Description**: 특정 사용자에게 쿠폰을 발급합니다.

**Request**

- **Body**:
    
    ```json

    {
      "userId": "string",
      "couponId": "int"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json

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

    {
      "error": "Coupon not found",
      "message": "해당 쿠폰이 존재하지 않습니다."
    }
    
    ```
    
- **Error (409 Conflict)**: 잔여 수량 없음
    
    ```json

    {
      "error": "Coupon out of stock",
      "message": "쿠폰 잔여 수량이 없습니다."
    }
    
    ```
    

**Error Handling**

- Coupon not found (404)
- Coupon out of stock (409)

---

# 상품 조회 API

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

# 장바구니 추가 API

**Endpoint**

- `POST /cart/add`
- **Method**: POST
- **Description**: 사용자가 장바구니에 상품을 추가합니다.

**Request**

- **Body**:
    
    ```json

    {
      "userId": "string",
      "productId": "int",
      "amount": "int"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json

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

    {
      "error": "Product not found",
      "message": "해당 상품이 존재하지 않습니다."
    }
    
    ```
    
- **Error (409 Conflict)**: 재고 부족
    
    ```json

    {
      "error": "Insufficient stock",
      "message": "해당 상품의 재고가 부족합니다."
    }
    
    ```
    

**Error Handling**

- Product not found (404)
- Insufficient stock (409)

---

# 주문 생성 API

**Endpoint**

- `POST /orders/create`
- **Method**: POST
- **Description**: 사용자의 주문을 생성합니다.

**Request**

- **Body**:
    
    ```json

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

# 결제 API

**Endpoint**

- `POST /payments/process`
- **Method**: POST
- **Description**: 사용자의 주문에 대해 결제를 처리합니다.

**Request**

- **Body**:
    
    ```json

    {
      "userId": "string",
      "orderId": "int",
      "paymentAmount": "double"
    }
    
    ```
    

**Response**

- **Success (200 OK)**:
    
    ```json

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

    {
      "error": "Insufficient balance",
      "message": "잔액이 부족합니다."
    }
    
    ```
    

**Error Handling**

- Insufficient balance (403)

---

# 상위 5개 인기 상품 조회 API

- **Endpoint**: `GET /products/top-sales`
- **Request**:
    - Query Parameters: 없음
- **Response**:
    - Status Code: `200 OK`
    - Body (예시):
        
        ```json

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