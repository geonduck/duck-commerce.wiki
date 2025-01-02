---

### **잔액 조회 API**

- **Endpoint**: `GET /api/v1/balance/{userId}`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "userId": "geonduck",
            "amount": 30000,
            "lastUpdated": "2024-12-15T15:30:00"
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

### **잔액 충전 API**

- **Endpoint**: `POST /api/v1/balance/charge`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "geonduck",
          "amount": 20000
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "userId": "geonduck",
            "amount": 50000,
            "lastUpdated": "2025-01-02T15:30:00"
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

### **쿠폰 조회 API**

- **Endpoint**: `GET /api/v1/coupons/{userId}`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "couponId": 3,
              "message": "3천원 할일",
              "issuance": 1
            },
            {
              "couponId": 2,
              "message": "2천원 할인",
              "issuance": 1
            }
          ]
        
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

### **쿠폰 조회 API**

- **Endpoint**: `GET /api/v1/coupons`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "couponId": 3,
              "message": "3천원 할일",
              "issuance": 29
            },
            {
              "couponId": 2,
              "message": "2천원 할인",
              "issuance": 15
            }
          ]
        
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

### **쿠폰 발급 API**

- **Endpoint**: `POST /api/v1/coupons/assign`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "geonduck",
          "amount": 7
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "couponId": 0,
            "message": "5천원 할인",
            "issuance": 1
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

### **상품 조회 API**

- **Endpoint**: `GET /api/v1/products`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "name": "반짝반짝 자라나라 머리머리",
              "price": 300000,
              "stock": 50
            },
            {
              "name": "춤추는 째와 노래하는 희",
              "price": 200000,
              "stock": 20
            },
            {
              "name": "흩날리는 민의 눈물",
              "price": 130000,
              "stock": 60
            }
          ]
        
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

### **상위 5개 상품 조회 API**

- **Endpoint**: `GET /api/v1/products/top5`
- **Request**: 없음
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "name": "반짝반짝 자라나라 머리머리",
              "price": 300000,
              "stock": 15
            },
            {
              "name": "춤추는 째와 노래하는 희",
              "price": 200000,
              "stock": 10
            },
            {
              "name": "흩날리는 민의 눈물",
              "price": 130000,
              "stock": 6
            }
          ]
        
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

### **장바구니 조회 API**

- **Endpoint**: `GET /api/v1/cart/{userId}`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "name": "반짝반짝 자라나라 머리머리",
              "productId": 2,
              "amount": 2
            },
            {
              "name": "춤추는 째와 노래하는 희",
              "productId": 3,
              "amount": 3
            }
          ]
        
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

### **장바구니 추가 API**

- **Endpoint**: `POST /api/v1/cart/add`
- **Request**:
    - Body:
        
        ```json
        {
          "userId": "geonduck",
          "productId": 2,
          "amount": 7
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "name": "흩날리는 민의 눈물",
            "productId": 2,
            "amount": 7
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

### **주문 조회 API**

- **Endpoint**: `GET /api/v1/orders/{userId}`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "userId": "geonduck",
              "orderId": 3,
              "status": "결제 대기 중"
            },
            {
              "userId": "geonduck",
              "orderId": 2,
              "status": "배송 완료"
            }
          ]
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

### **주문 생성 API**

- **Endpoint**: `POST /api/v1/orders/add`
- **Request**:
    - Body:
        
        ```json
        
        {
          "userId": "geonduck",
          "cartItems": [2, 3, 4]
        }
        
        ```
        
- **Response**:
    - 성공: `201 Created`
        
        ```json
        {
            "userId": "geonduck",
            "orderId": 5,
            "status": "쿠폰 사용 여부 확인"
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

### **쿠폰 적용 API**

- **Endpoint**: `POST /api/v1/orders/{orderId}/apply-coupon`
- **Request**:
    - Path: `{orderId}`
    - Body:
        
        ```json
        {
          "userId": "geonduck",
          "couponId": 3
        }
        
        ```
        
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "userId": "geonduck",
            "orderId": 2,
            "status": "5천원 할인"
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

### **결제 조회 API**

- **Endpoint**: `GET /api/v1/payments/{userId}`
- **Request**
- **Response**:
    - 성공: `200 OK`
        
        ```json
        [
            {
              "userId": "geonduck",
              "orderId": 3,
              "status": "결제 대기 중"
            },
            {
              "userId": "geonduck",
              "orderId": 2,
              "status": "결제 완료"
            }
          ]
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

### **결제 API**

- **Endpoint**: `POST /api/v1/orders/{orderId}/pay`
- **Request**:
    - Path: `{orderId}`
- **Response**:
    - 성공: `200 OK`
        
        ```json
        {
            "userId": "geonduck",
            "orderId": 5,
            "status": "결제 완료"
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

---