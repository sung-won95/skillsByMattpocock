---
name: write-a-skill
description: 적절한 구조, 점진적 공개, 번들 리소스를 갖춘 새 에이전트 스킬을 만듭니다. 사용자가 새 스킬을 생성, 작성, 구축하려 할 때 사용하세요.
---

# 스킬 작성

## 프로세스

1. **요구사항 수집** - 사용자에게 다음 사항을 질문합니다.
   - 스킬이 다룰 작업/영역은 무엇인가요?
   - 어떤 구체적인 사용 사례를 처리해야 합니까?
   - 실행 가능한 스크립트가 필요한가요, 아니면 지침만 필요한가요?
   - 포함할 참고 자료가 있나요?

2. **스킬 초안** - 생성:
   - 간결한 지침이 포함된 SKILL.md
   - 내용이 500줄을 초과하는 경우 추가 참조 파일
   - 결정적 작업이 필요한 경우 유틸리티 스크립트

3. **사용자와 함께 검토** - 초안을 제시하고 다음과 같이 질문합니다.
   - 여기에는 귀하의 사용 사례가 포함됩니까?
   - 누락되었거나 불분명한 내용이 있나요?
   - 어떤 섹션이 더 상세하거나 덜 상세해야 합니까?

## 스킬 구조

```
skill-name/
├── SKILL.md           # Main instructions (required)
├── REFERENCE.md       # Detailed docs (if needed)
├── EXAMPLES.md        # Usage examples (if needed)
└── scripts/           # Utility scripts (if needed)
    └── helper.js
```

## SKILL.md 템플릿

```md
---
name: skill-name
description: Brief description of capability. Use when [specific triggers].
---

# Skill Name

## Quick start

[Minimal working example]

## Workflows

[Step-by-step processes with checklists for complex tasks]

## Advanced features

[Link to separate files: See [REFERENCE.md](REFERENCE.md)]
```

## 설명 요구사항

description은 어떤 스킬을 로드할지 결정할 때 **에이전트가 볼 수 있는 유일한 정보**입니다. 설치된 다른 모든 스킬의 description과 함께 시스템 프롬프트에 표시됩니다. 에이전트는 이 설명을 읽고 사용자 요청에 맞는 스킬을 선택합니다.

**목표**: 에이전트에게 다음 사항을 알 수 있을 만큼 충분한 정보를 제공하세요.

1. 이 스킬이 제공하는 기능
2. 트리거 시기/이유(특정 키워드, 컨텍스트, 파일 형식)

**형식**:

- 최대 1024자
- 3인칭으로 쓰세요
- 첫 번째 문장: 그것이 하는 일
- 두 번째 문장: "[특정 트리거]일 때 사용하세요."

**좋은 예**:

```
Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

**나쁜 예**:

```
Helps with documents.
```

나쁜 예는 에이전트가 이 스킬을 다른 문서 스킬과 구별할 방법을 제공하지 않습니다.

## 스크립트를 추가해야 하는 경우

다음과 같은 경우 유틸리티 스크립트를 추가하세요.

- 작업이 결정적입니다(검증, 서식 지정).
- 같은 코드가 반복적으로 생성됩니다.
- 오류에는 명시적인 처리가 필요합니다.

스크립트는 토큰을 저장하고 생성된 코드에 비해 안정성을 향상시킵니다.

## 파일을 분할하는 경우

다음과 같은 경우 별도의 파일로 분할합니다.

- SKILL.md가 100줄을 초과합니다.
- 콘텐츠가 별도의 도메인을 가집니다(예: 재무 스키마와 판매 스키마).
- 고급 기능이 드물게만 필요합니다.

## 체크리스트 검토

초안을 작성한 후 다음을 확인하세요.

- [ ] 설명에는 트리거("다음 경우에 사용...")가 포함됩니다.
- [ ] 100줄 미만의 SKILL.md
- [ ] 시간에 민감한 정보 없음
- [ ] 일관된 용어
- [ ] 구체적인 예시가 포함되어 있습니다.
- [ ] 한 수준 깊이의 참조
