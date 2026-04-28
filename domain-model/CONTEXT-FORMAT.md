# CONTEXT.md 형식

## 구조

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Order**:
{A concise description of the term}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment sent to a customer after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places orders.
_Avoid_: Client, buyer, account

## Relationships

- An **Order** produces one or more **Invoices**
- An **Invoice** belongs to exactly one **Customer**

## Example dialogue

> **Dev:** "When a **Customer** places an **Order**, do we create the **Invoice** immediately?"
> **Domain expert:** "No — an **Invoice** is only generated once a **Fulfillment** is confirmed."

## Flagged ambiguities

- "account" was used to mean both **Customer** and **User** — resolved: these are distinct concepts.
```

## 규칙

- **의견을 분명히 가지세요.** 같은 개념에 여러 단어가 쓰이면 가장 좋은 용어를 선택하고, 나머지는 피해야 할 별칭으로 나열하세요.
- **모호함을 명시적으로 표시하세요.** 용어가 모호하게 사용되면 명확한 해결책과 함께 "Flagged ambiguities"에 기록하세요.
- **정의를 엄격하게 유지하세요.** 최대 한 문장입니다. 그것이 아닌 것보다 그것이 무엇인지 정의하세요.
- **관계 표시.** 굵은 용어 이름을 사용하고 분명한 경우 카디널리티를 표현합니다.
- **이 프로젝트의 맥락에 특화된 용어만 포함하세요.** 일반적인 프로그래밍 개념(타임아웃, 오류 타입, 유틸리티 패턴)은 프로젝트에서 널리 쓰이더라도 여기에 속하지 않습니다. 용어를 추가하기 전에 이렇게 물어보세요. 이 컨텍스트에 고유한 개념인가, 아니면 일반적인 프로그래밍 개념인가? 전자만 포함합니다.
- **자연스러운 클러스터가 보이면 부제목 아래에 용어를 그룹화하세요.** 모든 용어가 하나의 응집된 영역에 속한다면 단순 목록으로 충분합니다.
- **예시 대화를 작성하세요.** 개발자와 도메인 전문가 사이의 대화로, 용어가 자연스럽게 상호작용하는 모습과 관련 개념 사이의 경계를 보여주세요.

## 단일 및 다중 컨텍스트 레포지토리

**단일 컨텍스트(대부분의 레포지토리):** 레포지토리 루트에 하나의 `CONTEXT.md`.

**다중 컨텍스트:** 레포지토리 루트의 `CONTEXT-MAP.md`에는 컨텍스트, 컨텍스트의 위치, 서로의 관계가 나열됩니다.

```md
# Context Map

## Contexts

- [Ordering](./src/ordering/CONTEXT.md) — receives and tracks customer orders
- [Billing](./src/billing/CONTEXT.md) — generates invoices and processes payments
- [Fulfillment](./src/fulfillment/CONTEXT.md) — manages warehouse picking and shipping

## Relationships

- **Ordering → Fulfillment**: Ordering emits `OrderPlaced` events; Fulfillment consumes them to start picking
- **Fulfillment → Billing**: Fulfillment emits `ShipmentDispatched` events; Billing consumes them to generate invoices
- **Ordering ↔ Billing**: Shared types for `CustomerId` and `Money`
```

스킬은 어떤 구조가 적용되는지 추론합니다.

- `CONTEXT-MAP.md`가 존재하는 경우 이를 읽고 컨텍스트를 찾으세요.
- 루트 `CONTEXT.md`만 존재하는 경우 단일 컨텍스트
- 둘 다 존재하지 않으면 첫 번째 용어가 정리될 때 루트 `CONTEXT.md`를 늦게 생성합니다.

여러 컨텍스트가 존재하는 경우 현재 주제가 어느 컨텍스트와 관련되어 있는지 추론합니다. 불분명하면 질문하세요.
