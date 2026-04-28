---
name: ubiquitous-language
description: 현재 대화에서 DDD 스타일의 유비쿼터스 언어 용어집을 추출하여 모호성을 표시하고 표준 용어를 제안합니다. UBIQUITOUS_LANGUAGE.md에 저장됩니다. 사용자가 도메인 용어 정의, 용어집 구축, 용어 강화, 유비쿼터스 언어 생성, "도메인 모델" 또는 "DDD" 언급을 원할 때 사용합니다.
disable-model-invocation: true
---

# 유비쿼터스 언어

현재 대화에서 도메인 용어를 추출하여 일관된 용어집으로 형식화하고 로컬 파일에 저장합니다.

## 프로세스

1. **대화를 스캔**하여 도메인 관련 명사, 동사 및 개념을 찾아보세요.
2. **문제 식별**:
   - 다른 개념에 동일한 단어가 사용됨(모호함)
   - 동일한 개념에 사용되는 다른 단어(동의어)
   - 모호하거나 과부하된 용어
3. **독립적인 용어 선택이 포함된 표준 용어집 제안**
4. **아래 형식을 사용하여 작업 디렉토리의 `UBIQUITOUS_LANGUAGE.md`**에 씁니다.
5. 대화에 인라인으로 **요약 출력**

## 출력 형식

다음 구조로 `UBIQUITOUS_LANGUAGE.md` 파일을 작성합니다.

```md
# Ubiquitous Language

## Order lifecycle

| Term        | Definition                                              | Aliases to avoid      |
| ----------- | ------------------------------------------------------- | --------------------- |
| **Order**   | A customer's request to purchase one or more items      | Purchase, transaction |
| **Invoice** | A request for payment sent to a customer after delivery | Bill, payment request |

## People

| Term         | Definition                                  | Aliases to avoid       |
| ------------ | ------------------------------------------- | ---------------------- |
| **Customer** | A person or organization that places orders | Client, buyer, account |
| **User**     | An authentication identity in the system    | Login, account         |

## Relationships

- An **Invoice** belongs to exactly one **Customer**
- An **Order** produces one or more **Invoices**

## Example dialogue

> **Dev:** "When a **Customer** places an **Order**, do we create the **Invoice** immediately?"
> **Domain expert:** "No — an **Invoice** is only generated once a **Fulfillment** is confirmed. A single **Order** can produce multiple **Invoices** if items ship in separate **Shipments**."
> **Dev:** "So if a **Shipment** is cancelled before dispatch, no **Invoice** exists for it?"
> **Domain expert:** "Exactly. The **Invoice** lifecycle is tied to the **Fulfillment**, not the **Order**."

## Flagged ambiguities

- "account" was used to mean both **Customer** and **User** — these are distinct concepts: a **Customer** places orders, while a **User** is an authentication identity that may or may not represent a **Customer**.
```

## 규칙

- **독단적이어야 합니다.** 동일한 개념에 대해 여러 단어가 존재하는 경우 가장 좋은 단어를 선택하고 다른 단어는 별칭으로 나열하여 피하십시오.
- **명시적으로 충돌을 표시합니다.** 대화에서 용어가 모호하게 사용된 경우 명확한 권장 사항과 함께 "플래그된 모호함" 섹션에서 해당 용어를 언급하세요.
- **도메인 전문가와 관련된 용어만 포함하세요.** 도메인 언어에서 의미가 없는 모듈이나 클래스의 이름은 건너뛰세요.
- **정의를 엄격하게 유지하세요.** 최대 한 문장입니다. 그것이 무엇인지가 아니라 그것이 무엇인지 정의하십시오.
- **관계 표시.** 굵은 용어 이름을 사용하고 분명한 경우 카디널리티를 표현합니다.
- **도메인 용어만 포함하세요.** 도메인별 의미가 없으면 일반적인 프로그래밍 개념(배열, 함수, 끝점)을 건너뛰세요.
- **자연스러운 클러스터가 나타날 때(예: 하위 도메인, 수명 주기 또는 행위자 기준) 용어를 여러 테이블로 그룹화합니다**. 각 그룹에는 고유한 제목과 표가 있습니다. 모든 용어가 단일 결합 도메인에 속하는 경우 하나의 테이블이면 충분합니다. 강제로 그룹화하지 마세요.
- **대화 예시를 작성하세요.** 용어가 어떻게 자연스럽게 상호 작용하는지 보여주는 개발자와 도메인 전문가 간의 짧은 대화(3~5회 교환)입니다. 대화에서는 관련 개념 간의 경계를 명확히 하고 사용되는 용어를 정확하게 보여주어야 합니다.

<example>

## 예시 대화

> **개발자:** "Docker 없이 **동기화 서비스**를 어떻게 테스트하나요?"

> **도메인 전문가:** "**Docker 레이어** 대신 **파일 시스템 레이어**를 제공합니다. 동일한 **샌드박스 서비스** 인터페이스를 구현하지만 로컬 디렉터리를 **sandbox**로 사용합니다."

> **개발자:** "그래서 **sync-in**이(가) 여전히 **bundle**을 생성하고 압축을 풀고 있다는 겁니까?"

> **도메인 전문가:** "정확합니다. **동기화 서비스**는 어느 레이어와 통신하는지 모릅니다. `exec` 및 `copyIn`을 호출합니다. **파일 시스템 레이어**는 이를 로컬 셸 명령으로 실행합니다."

</example>

## 재실행

동일한 대화에서 다시 호출되는 경우:

1. 기존 `UBIQUITOUS_LANGUAGE.md` 읽기
2. 후속 논의에서 새로운 용어를 통합합니다.
3. 이해가 발전한 경우 정의 업데이트
4. 새로운 모호함을 다시 표시
5. 새로운 용어를 포함하도록 예제 대화를 다시 작성하세요.
