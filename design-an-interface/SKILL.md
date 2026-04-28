---
name: design-an-interface
description: 병렬 서브에이전트를 사용해 한 모듈에 대한 완전히 다른 여러 인터페이스 설계를 생성합니다. 사용자가 API를 설계하거나, 인터페이스 옵션을 탐색하거나, 모듈 형태를 비교하고 싶어 하거나, "design it twice"를 언급할 때 사용하세요.
---

# 인터페이스 설계

"A Philosophy of Software Design"의 "Design It Twice"를 기반으로 합니다. 첫 번째 아이디어가 최선일 가능성은 낮습니다. 완전히 다른 여러 설계를 만든 뒤 비교하세요.

## 작업흐름

### 1. 요구사항 수집

설계하기 전에 다음을 이해하세요.

- [ ] 이 모듈은 어떤 문제를 해결합니까?
- [ ] 호출자는 누구입니까? (다른 모듈, 외부 사용자, 테스트)
- [ ] 주요 작업은 무엇입니까?
- [ ] 제약이 있나요? (성능, 호환성, 기존 패턴)
- [ ] 내부에 숨겨야 할 것과 외부에 노출해야 할 것은 무엇입니까?

질문: "이 모듈은 무엇을 해야 합니까? 누가 사용할 것입니까?"

### 2. 설계안 생성(병렬 서브에이전트)

Task 도구를 사용해 3개 이상의 서브에이전트를 동시에 실행합니다. 각 에이전트는 **완전히 다른** 접근 방식을 내야 합니다.

```
Prompt template for each sub-agent:

Design an interface for: [module description]

Requirements: [gathered requirements]

Constraints for this design: [assign a different constraint to each agent]
- Agent 1: "Minimize method count - aim for 1-3 methods max"
- Agent 2: "Maximize flexibility - support many use cases"
- Agent 3: "Optimize for the most common case"
- Agent 4: "Take inspiration from [specific paradigm/library]"

Output format:
1. Interface signature (types/methods)
2. Usage example (how caller uses it)
3. What this design hides internally
4. Trade-offs of this approach
```

### 3. 설계안 제시

각 설계안을 다음과 함께 보여주세요.

1. **인터페이스 시그니처** - 타입, 메서드, 매개변수
2. **사용 예시** - 호출자가 실제로 어떻게 사용하는지
3. **숨기는 것** - 내부에 감춰지는 복잡성

사용자가 비교하기 전에 각 접근 방식을 충분히 이해할 수 있도록 설계안을 순서대로 제시하세요.

### 4. 디자인 비교

모든 설계안을 보여준 뒤 다음 기준으로 비교하세요.

- **인터페이스 단순성**: 더 적은 메서드, 더 단순한 매개변수
- **범용 vs 특수**: 유연성 vs 집중
- **구현 효율성**: 이 형태가 효율적인 내부 구현을 가능하게 합니까?
- **깊이**: 상당한 복잡성을 숨기는 작은 인터페이스(좋음) vs 얇은 구현을 가진 큰 인터페이스(나쁨)
- **올바른 사용의 용이성** vs **오용의 용이성**

표가 아니라 글로 장단점을 설명하세요. 설계안들이 가장 크게 갈라지는 지점을 강조하세요.

### 5. 합성

가장 좋은 설계는 여러 옵션에서 얻은 통찰을 결합하는 경우가 많습니다. 이렇게 질문하세요.

- "주요 사용 사례에 가장 잘 맞는 설계는 무엇인가요?"
- "다른 디자인의 요소 중 통합할 가치가 있는 요소가 있나요?"

## 평가기준

"A Philosophy of Software Design"에서:

**인터페이스 단순성**: 더 적은 메서드, 더 단순한 매개변수 = 배우기 쉽고 올바르게 사용하기 쉽습니다.

**범용**: 변경 없이 향후 사용 사례를 처리할 수 있습니다. 하지만 지나친 일반화는 주의하세요.

**구현 효율성**: 인터페이스 형태가 효율적인 구현을 가능하게 하나요? 아니면 어색한 내부 구조를 강요하나요?

**깊이**: 상당한 복잡성을 숨기는 작은 인터페이스 = 딥 모듈(좋음). 얇은 구현을 가진 큰 인터페이스 = 섈로우 모듈(피해야 함).

## 안티 패턴

- 서브에이전트가 비슷한 설계를 내지 않게 하세요. 근본적으로 다르게 만들도록 강제하세요.
- 비교를 건너뛰지 마세요. 가치는 대비에서 나옵니다.
- 구현하지 마세요. 이 스킬은 순수하게 인터페이스 형태에 관한 것입니다.
- 구현 노력을 기반으로 평가하지 마세요.
