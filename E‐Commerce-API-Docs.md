<h1>Swagger API Docs</h1>

<img width="800" alt="image" src="https://github.com/seungjjun/e-commerce/assets/104769120/dbec503f-ccf0-4096-a43d-49b87b08f434">

---

<h1>상품 리스트 조회 API</h1>
<p>상품 목록을 얻는다. 상품 목록에는 간소화된 정보만 포함된다.</p>
<h2>Endpoint</h2>

**`GET /products`**

<h2>Request</h2>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;products&quot; : [
      {
         &quot;id&quot; : 123,
         &quot;name&quot; : &quot;후드티&quot;,
         &quot;price&quot; : 52000
      } ...
   ]
}

</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 상품 리스트를 정상적으로 불러옴


<h1>상품 상세 조회 API</h1>
<p>요청한 상품의 상세 정보를 얻는다.</p>
<h2>Endpoint</h2>

**`GET /products/{productId}`**

<h2>Request</h2>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;id&quot; : 123,
   &quot;name&quot; : &quot;맨투맨&quot;,
   &quot;price&quot; : 52000,
   &quot;stockQuantity&quot; : 7,
   &quot;description&quot; : &quot;편한 맨투맨&quot;
}

</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 상품 정보를 정상적으로 불러옴
404 Not Found | 상품 정보를 찾지 못함


<h2>Error</h2>

<h1>잔액 충전 API</h1>
<p>요청한 사용자의 포인트를 충전한다.</p>
<h2>Endpoint</h2>

**`PATCH /accounts/{userId}/charge`**

<h2>Request</h2>
<pre><code class="language-java">{
   &quot;amount&quot; : 5000
}
</code></pre>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;balance&quot; : 10000
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 정상적으로 충전 성공
400 Bad Request | 충전 금액이 잘못됨 (e.g 음수 or 0)
400 Bad Request | 사용자를 id 값이 올바르지 않음


<h2>Error</h2>
<ul>
<li>잘못된 userId값을 요청받았은 경우</li>
</ul>

<h1>잔액 조회 API</h1>
<p>특정 사용자 잔액 얻는다.</p>
<p>특정 사용자의 id값이 url에 노출되지 않도록 실 서비스에선 인증된 사용자의 Authorization 객체로 사용자를 식별한다.</p>
<h2>Endpoint</h2>

**`GET /accounts/{userId}/balance`**

<h2>Request</h2>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;amount&quot; : 50000
}

</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 잔액을 정상적으로 반환
400 Bad Request | 충전 금액이 잘못됨 (e.g 음수 or 0)
400 Bad Request | 사용자를 id 값이 올바르지 않음


<h2>Error</h2>
<ul>
<li>잘못된 userId값을 요청받았은 경우</li>
</ul>

<h1>주문 API</h1>

<p>특정 사용자가 요청한 상품을 모두 주문한다.</p>

<h2>Endpoint</h2>

**`POST /orders/{userId}`**

<h2>Request</h2>
<pre><code class="language-java">{
   &quot;receiver&quot; : {
      &quot;name&quot; : 홍길동,
      &quot;address&quot; : 서울시 송파구,
      &quot;phoneNumber&quot; : 01012345678
   },
   &quot;products&quot; : [
      {
         &quot;id&quot; : 1,
         &quot;quantity&quot; : 2
      },
      {
         &quot;id&quot; : 2,
         &quot;quantity&quot; : 1
      } ...
   ],
   &quot;paymentAmount&quot; : 68000
}

</code></pre>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;orderId&quot; : 1,
   &quot;receiver&quot; : {
      &quot;name&quot; : 홍길동,
      &quot;address&quot; : 서울시 송파구,
      &quot;phoneNumber&quot; : 01012345678
   },
   &quot;payAmount&quot; : 108000m
   &quot;status&quot; : &quot;COMPLETED&quot;
   &quot;ordered_at&quot; : "2024-04-02 13:00:00"
}

</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
201 Created | 주문 성공
400 Bad Request | 재고 부족으로 인한 주문 실패
404 Not Found | 상품 정보를 찾지 못함


<h2>Error</h2>
<ul>
<li>존재하지 않는 상품일 경우</li>
<li>재고 부족 에러</li>
</ul>

<h1>결제 API</h1>
<h2>Endpoint</h2>

**`POST /payments`**

<h2>Request</h2>
<pre><code class="language-java">{
   &quot;orderId&quot; : 1,
   &quot;amount&quot; : 54000,
   &quot;paymentMethod&quot; : &quot;CARD&quot;
}

</code></pre>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;transactionId&quot; : 1, (미정)
   &quot;message&quot; : &quot;결제가 완료되었습니다.&quot;,
   &quot;status&quot; : &quot;SUCCESS&quot;,
   &quot;paidAt&quot; : &quot;2024-04-02 13:00:00&quot;
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
201 Created | 주문 성공
400 Bad Request | 재고 부족으로 인한 주문 실패
404 Not Found | 상품 정보를 찾지 못함


<h2>Error</h2>
<ul>
<li></li>
</ul>

<h1>인기 판매 상품 조회 API</h1>
<h2>Endpoint</h2>

**`GET /products/popular`**

<h2>Request</h2>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;products&quot; : [
      {
         &quot;id&quot; : 123,
         &quot;name&quot; : &quot;후드티&quot;,
         &quot;price&quot; : 52000
      } ...
   ]
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 인기 판매 상품 리스트를 정상적으로 불러옴

<h1>장바구니 조회 API</h1>
<h2>Endpoint</h2>

**`GET /cart-items`**

<h2>Request</h2>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;cartItems&quot; : [
      {
         &quot;cartItemId&quot; : 1L,
         &quot;product&quot; : {
            &quot;id&quot; : 1L,
            &quot;name&quot; : &quot;후드티&quot;,
            &quot;thumbnail&quot; : &quot;url&quot;
         },
         &quot;unitPrice&quot; : 25000,
         &quot;quantity&quot; : 2,
         &quot;totalPrice&quot; 50000
      } ...
   ],
   &quot;totalPrice&quot; : 50000
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 장바구니 상품들을 정상적으로 불러옴

<h1>장바구니 추가 API</h1>
<h2>Endpoint</h2>

**`POST /carts-items/{userId}`**

<h2>Request</h2>
<pre><code class="language-java">{
   &quot;cartItems&quot; : [
      {
         &quot;itemId&quot; : 1L,
         &quot;quantity&quot; : 2
      },
      {
         &quot;itemId&quot; : 2L,
         &quot;quantity&quot; : 1
      } ...
   ]
}
</code></pre>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;message&quot; : &quot;SUCCESS&quot;
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
201 Created | 선택한 상품을 장바구니에 정상적으로 추가함
404 Not Found | 선택한 상품을 찾지 못했을 경우 실패

<h1>장바구니 삭제 API</h1>
<h2>Endpoint</h2>

**`DELETE or POST /cart-items/{userId}`**

<h2>Request</h2>
<pre><code class="language-java">{
   &quot;cartItemIdList&quot; : [1, 2]
}
</code></pre>
<h2>Response</h2>
<pre><code class="language-java">{
   &quot;message&quot; : &quot;SUCCESS&quot; 
}
</code></pre>
<h3>HTTP Status Code</h3>

HTTP Status Code | Description
-- | --
200 OK | 선택한 장바구니 상품을 정상적으로 삭제함
400 Bad Request | 장바구니에 존재하지 않는 상품을 삭제하려는 경우 실패
