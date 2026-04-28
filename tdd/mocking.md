# Mock을 사용할 때

**시스템 경계**에서만 mock:

- 외부 API(결제, 이메일 등)
- 데이터베이스(때때로 - 테스트 DB를 선호함)
- 시간/랜덤성
- 파일 시스템(때때로)

mock하지 마세요:

- 자신만의 클래스/모듈
- 내부 협력자
- 직접 통제하는 모든 것

## Mock하기 쉬운 설계

시스템 경계에서는 mock하기 쉬운 인터페이스를 설계하세요.

**1. 종속성 주입 사용**

내부적으로 생성하는 대신 외부 종속성을 전달합니다.

```typescript
// Easy to mock
function processPayment(order, paymentClient) {
  return paymentClient.charge(order.total);
}

// Hard to mock
function processPayment(order) {
  const client = new StripeClient(process.env.STRIPE_KEY);
  return client.charge(order.total);
}
```

**2. 범용 fetcher보다 SDK 스타일 인터페이스를 선호하세요**

조건부 로직이 들어간 범용 함수 하나 대신, 각 외부 작업에 맞는 구체적인 함수를 만드세요.

```typescript
// GOOD: Each function is independently mockable
const api = {
  getUser: (id) => fetch(`/users/${id}`),
  getOrders: (userId) => fetch(`/users/${userId}/orders`),
  createOrder: (data) => fetch('/orders', { method: 'POST', body: data }),
};

// BAD: Mocking requires conditional logic inside the mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

SDK 접근 방식의 의미는 다음과 같습니다.
- 각 mock는 하나의 특정 모양을 반환합니다.
- 테스트 설정에 조건부 로직이 없습니다.
- 테스트가 실행되는 엔드포인트를 더 쉽게 확인할 수 있습니다.
- 엔드포인트별 타입 안전성
