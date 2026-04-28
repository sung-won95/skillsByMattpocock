---
name: scaffold-exercises
description: lint를 통과하는 섹션, 문제, 해답, 설명 문서를 갖춘 연습 디렉터리 구조를 만듭니다. 사용자가 연습을 스캐폴드하거나, 연습 스텁을 생성하거나, 새 코스 섹션을 설정하려 할 때 사용하세요.
---

# 연습 스캐폴드

`pnpm ai-hero-cli internal lint`를 통과하는 연습 디렉터리 구조를 만든 다음 `git commit`으로 커밋합니다.

## 디렉터리 이름 지정

- **섹션**: `exercises/` 내부의 `XX-section-name/`(예: `01-retrieval-skill-building`)
- **연습**: 섹션 내부의 `XX.YY-exercise-name/`(예: `01.03-retrieval-with-bm25`)
- 섹션 번호 = `XX`, 연습 번호 = `XX.YY`
- 이름은 대시 케이스(소문자, 하이픈)입니다.

## 연습 변형

각 연습에는 다음 하위 폴더 중 하나 이상이 필요합니다.

- `problem/` - TODO가 있는 학생 작업 공간
- `solution/` - 참조 구현
- `explainer/` - 개념 자료, TODO 없음

스텁할 때 계획에서 달리 지정하지 않는 한 기본값은 `explainer/`입니다.

## 필수 파일

각 하위 폴더(`problem/`, `solution/`, `explainer/`)에는 다음과 같은 `readme.md`이 필요합니다.

- **비어 있지 않음**(실제 콘텐츠가 있어야 하며 단일 제목 줄이라도 작동함)
- 깨진 링크가 없습니다

스텁할 때 제목과 설명이 포함된 최소한의 추가 정보를 만듭니다.

```md
# Exercise Title

Description here
```

하위 폴더에 코드가 있으면 `main.ts`(1줄 초과)도 필요합니다. 스텁 단계에서는 Readme만 있는 연습도 괜찮습니다.

## 작업흐름

1. **계획 분석** - 섹션 이름, 연습 이름, 변형 타입 추출
2. **디렉터리 생성** - 각 경로에 대해 `mkdir -p`
3. **readme 스텁 생성** - 변형 폴더마다 제목이 있는 `readme.md` 하나 생성
4. **lint 실행** - `pnpm ai-hero-cli internal lint`로 검증
5. **오류 수정** - lint가 통과할 때까지 반복

## 린트 규칙 요약

린터(`pnpm ai-hero-cli internal lint`)는 다음을 확인합니다.

- 각 연습에는 하위 폴더(`problem/`, `solution/`, `explainer/`)가 있습니다.
- `problem/`, `explainer/` 또는 `explainer.1/` 중 하나 이상이 존재합니다.
- 기본 하위 폴더에 비어 있지 않은 `readme.md`가 있습니다.
- `.gitkeep` 파일 없음
- `speaker-notes.md` 파일 없음
- readme에 깨진 링크가 없습니다.
- readme에 `pnpm run exercise` 명령이 없습니다.
- Readme 전용이 아닌 경우 하위 폴더마다 `main.ts`가 필요합니다.

## 연습 이동/이름 변경

연습 번호를 다시 매기거나 연습을 이동할 때:

1. `git mv`(`mv` 아님)를 사용해 디렉터리 이름 변경 - git 기록 유지
2. 순서를 유지하려면 숫자 접두사를 업데이트하세요.
3. 이동 후 Lint를 다시 실행하세요.

예:

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 예: 계획에서 스텁

다음과 같은 계획이 주어졌을 때:

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

생성:

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

그런 다음 readme 스텁을 만듭니다.

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
