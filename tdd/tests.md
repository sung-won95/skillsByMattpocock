# 좋은 테스트와 나쁜 테스트

## 좋은 테스트

**통합 스타일**: 내부 부품의 모조품이 아닌 실제 인터페이스를 통해 테스트합니다.

```typescript
// GOOD: Tests observable behavior
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

특성:

- 사용자/호출자가 관심을 갖는 동작을 테스트합니다.
- 공개 API만 사용
- 내부 리팩터링을 견뎌냅니다.
- 방법이 아닌 무엇을 설명합니다.
- 테스트당 하나의 논리적 주장

## 나쁜 테스트

**구현 세부 테스트**: 내부 구조와 결합됩니다.

```typescript
// BAD: Tests implementation details
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

위험 신호:

- 내부 협력자를 조롱하는 행위
- 비공개 메서드 테스트
- 호출 횟수/주문 확인
- 동작 변경 없이 리팩토링할 때 테스트 중단
- 테스트 이름은 무엇을 아닌 어떻게를 설명합니다.
- 인터페이스가 아닌 외부 수단을 통해 검증

```typescript
// BAD: Bypasses interface to verify
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD: Verifies through interface
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  const retrieved = await getUser(user.id);
  expect(retrieved.name).toBe("Alice");
});
```
