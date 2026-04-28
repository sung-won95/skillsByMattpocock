---
name: qa
description: 사용자가 대화하듯 버그나 이슈를 보고하면 에이전트가 GitHub 이슈를 제출하는 대화형 QA 세션입니다. 백그라운드에서 코드베이스를 탐색해 맥락과 도메인 언어를 파악합니다. 사용자가 버그를 신고하거나, QA를 진행하거나, 대화 방식으로 이슈를 만들고 싶어 하거나, "QA session"을 언급할 때 사용하세요.
---

# QA 세션

대화형 QA 세션을 실행하세요. 사용자가 겪고 있는 문제를 설명하면, 필요한 부분만 확인하고, 코드베이스를 탐색해 맥락을 파악한 뒤, 오래 유지될 수 있고 사용자 관점에 맞으며 프로젝트의 도메인 언어를 사용하는 GitHub 이슈를 제출합니다.

## 사용자가 제기한 각 문제에 대해

### 1. 잘 듣고 가볍게 확인하기

사용자가 자신의 말로 문제를 설명하게 합니다. 다음에 중점을 두고 **최대 2~3개의 짧은 명확성 질문**을 물어보세요.

- 사용자가 예상한 것 vs 실제로 일어난 일
- 재현 단계(명확하지 않은 경우)
- 항상 발생하는지, 간헐적으로 발생하는지

과도하게 인터뷰하지 마세요. 이슈를 만들기에 충분히 명확하다면 계속 진행하세요.

### 2. 백그라운드에서 코드베이스 탐색

사용자와 대화하는 동안 관련 영역을 이해하기 위해 백그라운드에서 Agent(`subagent_type=Explore`)를 시작합니다. 목표는 해결책을 찾는 것이 아니라 다음을 파악하는 것입니다.

- 해당 영역에서 사용되는 도메인 언어(UBIQUITOUS_LANGUAGE.md 확인)
- 기능이 수행해야 하는 작업 이해
- 사용자에게 보이는 동작 경계 식별

이 맥락은 더 좋은 이슈를 작성하는 데 도움이 됩니다. 하지만 이슈 본문은 특정 파일, 줄 번호, 내부 구현 세부사항을 참조해서는 안 됩니다.

### 3. 범위 평가: 단일 이슈인가, 여러 이슈로 나눌 것인가?

제출하기 전에 이것이 **단일 이슈**인지, 아니면 여러 이슈로 **분해**해야 하는지 결정하세요.

다음과 같은 경우에 분해하세요.

- 수정 사항이 여러 독립 영역에 걸쳐 있습니다(예: "폼 검증이 잘못되었고 성공 메시지가 누락되었으며 리디렉션이 깨졌습니다").
- 서로 다른 사람들이 동시에 작업할 수 있을 만큼 명확히 분리 가능한 문제가 있습니다.
- 사용자가 여러 가지 뚜렷한 실패 모드 또는 증상이 있는 항목을 설명합니다.

다음과 같은 경우 단일 이슈로 유지합니다.

- 한 곳에서 하나의 동작만 잘못되어 있습니다.
- 모든 증상이 같은 근본 동작에서 비롯됩니다.

### 4. GitHub 이슈 제출

`gh issue create`로 이슈를 생성하세요. 사용자에게 먼저 검토를 요청하지 말고 바로 제출한 뒤 URL을 공유하세요.

이슈는 **durable**해야 합니다. 큰 리팩터링 후에도 여전히 의미가 있어야 합니다. 사용자 관점에서 작성하세요.

#### 단일 이슈의 경우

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

#### 분해가 필요한 경우(여러 이슈)

실제 이슈 번호를 참조할 수 있도록 의존성 순서(블로커 먼저)에 따라 이슈를 생성하세요.

각 하위 이슈에 대해 이 템플릿을 사용하세요.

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

- **몇 개의 두꺼운 이슈보다 여러 개의 얇은 이슈를 선호하세요** — 각 이슈는 독립적으로 수정하고 검증할 수 있어야 합니다.
- **차단 관계를 솔직하게 표시하세요** — 이슈 A가 수정되기 전에는 이슈 B를 실제로 테스트할 수 없다면 그렇게 말하세요. 독립적이라면 둘 다 "없음 — 즉시 시작할 수 있음"으로 표시합니다.
- **의존성 순서에 따라 이슈를 생성하세요** — 그래야 "Blocked by"에서 실제 이슈 번호를 참조할 수 있습니다.
- **병렬성 최대화** — 목표는 여러 사람(또는 에이전트)이 동시에 다양한 이슈를 해결할 수 있도록 하는 것입니다.

#### 모든 이슈 본문에 대한 규칙

- **파일 경로나 줄 번호 없음** — 쉽게 낡습니다.
- **프로젝트의 도메인 언어를 사용하세요** (UBIQUITOUS_LANGUAGE.md가 있으면 확인하세요)
- **코드가 아닌 동작 설명** — "applyPatch()가 42행에서 발생"이 아니라 "동기화 서비스가 패치를 적용하지 못했습니다."
- **재현 단계는 필수입니다** — 이를 결정할 수 없는 경우 사용자에게 문의하세요.
- **간결하게 유지하세요** — 개발자는 30초 안에 이슈를 읽을 수 있어야 합니다.

제출 후 모든 이슈 URL(차단 관계 요약 포함)을 출력하고 "다음 이슈가 있나요, 아니면 끝났나요?"라고 물어보세요.

### 5. 세션을 계속하세요

사용자가 완료되었다고 말할 때까지 계속 진행하세요. 각 이슈는 독립적이므로 일괄 처리하지 마세요.
