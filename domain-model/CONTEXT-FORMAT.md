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

- **독단적이어야 합니다.** 동일한 개념에 대해 여러 단어가 존재하는 경우 가장 좋은 단어를 선택하고 다른 단어는 별칭으로 나열하여 피하십시오.
- **플래그 충돌이 명시적으로 발생합니다.** 용어가 모호하게 사용되는 경우 명확한 해결 방법으로 "플래그된 모호성"을 명시하세요.
- **정의를 엄격하게 유지하세요.** 최대 한 문장입니다. 그것이 무엇인지가 아니라 그것이 무엇인지 정의하십시오.
- **관계 표시.** 굵은 용어 이름을 사용하고 분명한 경우 카디널리티를 표현합니다.
- **이 프로젝트의 상황에 특정한 용어만 포함하세요.** 일반적인 프로그래밍 개념(시간 초과, 오류 유형, 유틸리티 패턴)은 프로젝트에서 광범위하게 사용하더라도 속하지 않습니다. 용어를 추가하기 전에 다음과 같이 질문하십시오. 이것이 이 컨텍스트에 고유한 개념입니까, 아니면 일반적인 프로그래밍 개념입니까? 전자만이 속한다.
- **자연적인 클러스터가 나타날 때 부제목 아래 그룹 용어**. 모든 용어가 단일 응집 영역에 속하는 경우 단순 목록이 좋습니다.
- **예시 대화를 작성하세요.** 용어가 어떻게 자연스럽게 상호 작용하는지 보여주고 관련 개념 간의 경계를 명확히 하는 개발자와 도메인 전문가 간의 대화입니다.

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

- `CONTEXT-MAP.md`이 존재하는 경우 이를 읽고 컨텍스트를 찾으세요.
- 루트 `CONTEXT.md`만 존재하는 경우 단일 컨텍스트
- 둘 다 존재하지 않으면 첫 번째 용어가 해결될 때 루트 `CONTEXT.md`을 느리게 만듭니다.

여러 컨텍스트가 존재하는 경우 현재 주제가 어느 컨텍스트와 관련되어 있는지 추론합니다. 불분명한 경우 질문하십시오.
