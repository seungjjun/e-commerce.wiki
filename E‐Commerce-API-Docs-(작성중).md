# 상품 리스트 조회 API

상품 목록을 얻는다. 상품 목록에는 간소화된 정보만 포함된다.

## Endpoint

GET /products

## Request

## Response

```java
{
   "products" : [
      {
         "id" : 123,
         "name" : "후드티",
         "price" : 52000
      } ...
   ]
}
```

# 상품 상세 조회 API

## Endpoint

GET /products/{productId}

## Request

## Response

```java
{
   "id" : 123,
   "name" : "맨투맨",
   "price" : 52000,
   "stockQuantity" : 7,
   "description" : "편한 맨투맨"
}
```

## Error

- 존재하지 않는 상품일 경우
- 

# 잔액 충전 API

## Endpoint

- POST /accounts/{userId}/charge

## Request

## Response

## Error

# 잔액 조회 API

## Endpoint

GET /accounts/{userId}/balance

특정 사용자 잔액 얻는다.

특정 사용자의 id값이 url에 노출되지 않도록 실 서비스에선 인증된 사용자의 Authorization 객체로 사용자를 식별한다.

## Request

## Response

```java
{
   "amount" : 50000
}
```

## Error

잘못된 userId값을 요청받았은 경우

# 주문 API

## Endpoint

POST /orders/{userId}

## Request

```java
{
   "receiver" : {
      "name" : 홍길동,
      "address" : 서울시 송파구,
      "phoneNumber" : 01012345678
   },
   "product" : {
	    "id" : 1,
	    "quantity" : 2
   },
}
```

## Response

```java
{
   "orderId" : 1,
   "receiver" : {
      "name" : 홍길동,
      "address" : 서울시 송파구,
      "phoneNumber" : 01012345678
   },
   "product" : {
	    "id" : 1,
	    "name" : "후드티"
	    "quantity" : 2,
	    "unit_price" : 54000,
	    "total_price" : 108000
   },
   "total_price" : 108000,
   "status" : "COMPLETED"
}
```

## Error

- 존재하지 않는 상품일 경우
- 재고 부족 에러

# 결제 API

## Endpoint

POST /payments

## Request

```java
{
   "orderId" : 1,
   
}
```

## Response

## Error

- 잔액 부족 에러

# 인기 판매 상품 조회 API

## Endpoint

GET /products/popular