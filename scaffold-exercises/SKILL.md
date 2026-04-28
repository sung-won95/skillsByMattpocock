---
name: scaffold-exercises
description: Linting을 통과하는 섹션, 문제, 솔루션 및 설명이 포함된 연습 디렉터리 구조를 만듭니다. 사용자가 연습을 스캐폴드하거나, 연습 스텁을 생성하거나, 새 코스 섹션을 설정하려는 경우에 사용합니다.
---

# 비계 운동

`pnpm ai-hero-cli internal lint`을 전달하는 연습 디렉터리 구조를 만든 다음 `git commit`로 커밋합니다.

## 디렉터리 이름 지정

- **섹션**: `exercises/` 내부의 `XX-section-name/`(예: `01-retrieval-skill-building`)
- **연습**: 섹션 내부의 `XX.YY-exercise-name/`(예: `01.03-retrieval-with-bm25`)
- 섹션 번호 = `XX`, 연습 번호 = `XX.YY`
- 이름은 대시 케이스(소문자, 하이픈)입니다.

## 운동 변형

각 운동에는 다음 하위 폴더 중 하나 이상이 필요합니다.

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

하위 폴더에 코드가 있으면 `main.ts`(>1줄)도 필요합니다. 그러나 스텁의 경우 Readme 전용 연습은 괜찮습니다.

## 작업흐름

1. **계획 분석** - 섹션 이름, 운동 이름, 변형 유형 추출
2. **디렉토리 생성** - 각 경로에 대해 `mkdir -p`
3. **스텁 읽어보기 생성** - 제목이 있는 변형 폴더당 하나의 `readme.md`
4. **린트 실행** - `pnpm ai-hero-cli internal lint`을 사용하여 유효성을 검사하세요.
5. **오류 수정** - Lint가 통과할 때까지 반복

## 린트 규칙 요약

린터(`pnpm ai-hero-cli internal lint`)는 다음을 확인합니다.

- 각 운동에는 하위 폴더(`problem/`, `solution/`, `explainer/`)가 있습니다.
- `problem/`, `explainer/` 또는 `explainer.1/` 중 하나 이상이 존재합니다.
- `readme.md`이 존재하며 기본 하위 폴더에 비어 있지 않습니다.
- `.gitkeep` 파일 없음
- `speaker-notes.md` 파일 없음
- 읽어보기에 끊어진 링크가 없습니다.
- 추가 정보에 `pnpm run exercise` 명령이 없습니다.
- Readme 전용이 아닌 이상 하위 폴더당 `main.ts`이 필요합니다.

## 운동 이동/이름 바꾸기

운동 번호를 다시 매기거나 운동을 이동할 때:

1. `git mv`(`mv` 아님)을 사용하여 디렉토리 이름 바꾸기 - git 기록 유지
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

그런 다음 Readme 스텁을 만듭니다.

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```
