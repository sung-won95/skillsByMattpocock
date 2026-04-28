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

2. **부작용을 일으키기보다 결과를 반환하세요**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **작은 표면적**
   - 메서드가 적을수록 필요한 테스트도 적습니다.
   - 매개변수가 적을수록 테스트 설정이 단순해집니다.
