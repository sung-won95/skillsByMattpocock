# 테스트 가능성을 위한 인터페이스 디자인

좋은 인터페이스는 테스트를 자연스럽게 만듭니다.

1. **종속성을 허용하고 생성하지 마세요**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **결과를 반환하고 부작용은 발생하지 않습니다**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **작은 표면적**
   - 더 적은 방법 = 더 적은 테스트가 필요함
   - 더 적은 매개변수 = 더 간단한 테스트 설정
