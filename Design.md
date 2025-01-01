
[Milestone](https://www.notion.so/16bb66df2fa7805dbbc0ebdde34eae46?pvs=21)

---
# V10

```
Balance (잔액)

	userId: 사용자 ID
	amount: 잔액 금액
	lastUpdated: 마지막 업데이트 시각

BalanceHistory (잔액 이력)

	historyId: 이력 ID
	userId: 사용자 ID
	amountChanged: 변화한 금액
	balanceBefore: 이전 잔액
	balanceAfter: 이후 잔액
	reason: 변화 상태 // 충전, 결제 등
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

ProductSalesSummary (상품 통계)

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
## Flowchart
![diagram-export-2025 -1 -1 -오전-11_46_36](https://github.com/user-attachments/assets/e51501ea-fd11-496a-a8f0-27f34b03f86a)

---
## Sequence Diagram
### Charging
![Charging](https://github.com/user-attachments/assets/e6529f08-ca7b-41f4-9800-589e3baf506b)
### Coupon
![Coupon](https://github.com/user-attachments/assets/5cead1f5-d883-4aa7-936a-9ec2e8c4f0c9)
### Shopping Cart
![Shopping Cart](https://github.com/user-attachments/assets/cdcdf055-ccfe-4efb-bcac-6b3f74aec66a)
### Order
![Order](https://github.com/user-attachments/assets/2ac94f7a-c850-4e6e-9d7b-ce55a3246780)
### Pay
![Untitled diagram-2025-01-01-031343](https://github.com/user-attachments/assets/aa89626c-cafe-4abe-a52f-b2355761fa2a)
### top5
![top5](https://github.com/user-attachments/assets/b35f7b93-d580-4c9d-8f46-b6ebdc63816b)


