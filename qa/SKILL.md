---
name: qa
description: 사용자가 대화를 통해 버그나 이슈를 보고하고 에이전트가 GitHub 이슈를 제출하는 대화형 QA 세션입니다. 컨텍스트 및 도메인 언어에 대해 백그라운드에서 코드베이스를 탐색합니다. 사용자가 버그 신고, QA 수행, 대화 방식으로 문제 신고 또는 'QA 세션' 언급을 원할 때 사용합니다.
---

# QA 세션

대화형 QA 세션을 실행하세요. 사용자가 발생한 문제를 설명합니다. 명확하고 컨텍스트에 대한 코드베이스를 탐색하고 내구성 있고 사용자 중심적이며 프로젝트의 도메인 언어를 사용하는 GitHub 이슈를 제출합니다.

## 사용자가 제기한 각 문제에 대해

### 1. 잘 듣고 가볍게 설명하기

사용자가 자신의 말로 문제를 설명하게 합니다. 다음에 중점을 두고 **최대 2~3개의 짧은 명확성 질문**을 물어보세요.

- 그들이 예상했던 것 vs 실제로 일어난 일
- 재현 단계(명확하지 않은 경우)
- 일관성이 있든 간헐적이든

과도한 인터뷰를 하지 마십시오. 설명이 제출하기에 충분히 명확하다면 계속 진행하세요.

### 2. 백그라운드에서 코드베이스 탐색

사용자와 대화하는 동안 관련 영역을 이해하기 위해 백그라운드에서 에이전트(subagent_type=Explore)를 시작합니다. 목표는 해결책을 찾는 것이 아니라 다음과 같습니다.

- 해당 영역에서 사용되는 도메인 언어를 알아보세요(UBIQUITOUS_LANGUAGE.md 확인).
- 기능이 수행해야 하는 작업 이해
- 사용자 대면 행동 경계 식별

이 컨텍스트는 더 나은 이슈를 작성하는 데 도움이 됩니다. 하지만 이슈 자체가 특정 파일, 줄 번호 또는 내부 구현 세부 정보를 참조해서는 안 됩니다.

### 3. 평가 범위: 단일 문제인가 아니면 고장인가?

제출하기 전에 이것이 **단일 문제**인지 아니면 여러 문제로 **분류**해야 하는지 결정하세요.

다음과 같은 경우에 분해하세요.

- 수정 사항은 여러 독립 영역에 걸쳐 있습니다(예: "양식 유효성 검사가 잘못되었고 성공 메시지가 누락되었으며 리디렉션이 중단되었습니다").
- 서로 다른 사람들이 동시에 작업할 수 있는 명확하게 분리 가능한 문제가 있습니다.
- 사용자가 여러 가지 뚜렷한 실패 모드 또는 증상이 있는 항목을 설명합니다.

다음과 같은 경우 단일 문제로 유지합니다.

- 한 곳에서 잘못된 행동이 하나 있는데
- 증상은 모두 동일한 근본 행동으로 인해 발생합니다.

### 4. GitHub 이슈 제출

`gh issue create`으로 문제를 생성하세요. 사용자에게 먼저 검토하도록 요청하지 마세요. URL을 제출하고 공유하세요.

문제는 **durable**이어야 합니다. 주요 리팩터링 후에도 여전히 의미가 있어야 합니다. 사용자의 관점에서 작성하세요.

#### 단일 문제의 경우

다음 템플릿을 사용하세요.

```
## What happened

[Describe the actual behavior the user experienced, in plain language]

## What I expected

[Describe the expected behavior]

## Steps to reproduce

1. [Concrete, numbered steps a developer can follow]
2. [Use domain terms from the codebase, not internal module names]
3. [Include relevant inputs, flags, or configuration]

## Additional context

[Any extra observations from the user or from codebase exploration that help frame the issue — e.g. "this only happens when using the Docker layer, not the filesystem layer" — use domain language but don't cite files]
```

#### 고장의 경우(여러 문제)

실제 이슈 번호를 참조할 수 있도록 종속성 순서(차단 요소부터)에 따라 문제를 생성하세요.

각 하위 문제에 대해 이 템플릿을 사용하세요.

```
## Parent issue

#<parent-issue-number> (if you created a tracking issue) or "Reported during QA session"

## What's wrong

[Describe this specific behavior problem — just this slice, not the whole report]

## What I expected

[Expected behavior for this specific slice]

## Steps to reproduce

1. [Steps specific to THIS issue]

## Blocked by

- #<issue-number> (if this issue can't be fixed until another is resolved)

Or "None — can start immediately" if no blockers.

## Additional context

[Any extra observations relevant to this slice]
```

분류를 생성할 때:

- **몇 가지 두꺼운 문제보다 얇은 문제가 여러 개 선호됨** - 각 문제는 독립적으로 수정 및 검증 가능해야 합니다.
- **차단 관계를 솔직하게 표시** — 문제 A가 수정될 때까지 문제 B를 실제로 테스트할 수 없는 경우 그렇다고 말합니다. 독립적인 경우 둘 다 "없음 — 즉시 시작할 수 있음"으로 표시합니다.
- **종속성 순서에 따라 문제를 생성**하면 '차단 대상'에서 실제 이슈 번호를 참조할 수 있습니다.
- **병렬성 최대화** — 목표는 여러 사람(또는 에이전트)이 동시에 다양한 이슈를 해결할 수 있도록 하는 것입니다.

#### 모든 이슈 기관에 대한 규칙

- **파일 경로나 줄 번호 없음** - 오래되었습니다.
- **프로젝트의 도메인 언어를 사용하세요** (UBIQUITOUS_LANGUAGE.md가 있으면 확인하세요)
- **코드가 아닌 동작 설명** — "applyPatch()가 42행에서 발생"이 아니라 "동기화 서비스가 패치를 적용하지 못했습니다."
- **재현 단계는 필수입니다** — 이를 결정할 수 없는 경우 사용자에게 문의하세요.
- **간결하게 유지하세요** — 개발자는 30초 안에 문제를 읽을 수 있어야 합니다.

제출 후 모든 문제 URL(차단 관계 요약 포함)을 인쇄하고 "다음 문제입니까, 아니면 끝났습니까?"라고 질문합니다.

### 5. 세션을 계속하세요

사용자가 완료되었다고 말할 때까지 계속 진행하세요. 각 이슈는 독립적이므로 일괄 처리하지 마세요.
