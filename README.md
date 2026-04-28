# 실제 엔지니어를 위한 에이전트 기술

바이브 코딩이 아닌 실제 엔지니어링을 위해 매일 사용하는 에이전트 기술입니다.

이러한 기술의 변경 사항과 제가 만든 새로운 스킬의 변경 사항을 확인하려면 제 뉴스레터에서 ~60,000명의 다른 개발자와 함께하실 수 있습니다.

[Sign Up To The Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 기획 및 디자인

이러한 기술은 코드를 작성하기 전에 문제를 충분히 생각해 보는 데 도움이 됩니다.

- **to-prd** — 현재 대화 컨텍스트를 PRD로 변환하고 GitHub 이슈로 제출합니다. 인터뷰가 없습니다. 이미 논의한 내용을 종합하면 됩니다.

  ```
  npx skills@latest add mattpocock/skills/to-prd
  ```

- **to-issues** — 수직 슬라이스을 사용하여 모든 계획, 사양 또는 PRD를 독립적으로 파악할 수 있는 GitHub 이슈로 나눕니다.

  ```
  npx skills@latest add mattpocock/skills/to-issues
  ```

- **grill-me** — 의사 결정 트리의 모든 분기가 해결될 때까지 계획이나 설계에 관해 끊임없이 인터뷰를 받으세요.

  ```
  npx skills@latest add mattpocock/skills/grill-me
  ```

- **design-an-interface** — 병렬 하위 에이전트를 사용하여 모듈에 대해 근본적으로 다른 여러 인터페이스 디자인을 생성합니다.

  ```
  npx skills@latest add mattpocock/skills/design-an-interface
  ```

- **request-refactor-plan** — 사용자 인터뷰를 통해 작은 커밋으로 상세한 리팩터링 계획을 만든 다음 GitHub 이슈로 제출하세요.

  ```
  npx skills@latest add mattpocock/skills/request-refactor-plan
  ```

## 개발

이러한 기술은 코드를 작성, 리팩터링 및 수정하는 데 도움이 됩니다.

- **tdd** — RED-GREEN-REFACTOR 루프를 사용한 테스트 중심 개발. 한 번에 하나의 수직 슬라이스으로 기능을 구축하거나 버그를 수정합니다.

  ```
  npx skills@latest add mattpocock/skills/tdd
  ```

- **triage-issue** — 코드베이스를 탐색하여 버그를 조사하고, 근본 원인을 식별하고, TDD 기반 수정 계획으로 GitHub 이슈를 제출합니다.

  ```
  npx skills@latest add mattpocock/skills/triage-issue
  ```

- **improve-codebase-architecture** — `CONTEXT.md`의 도메인 언어와 `docs/adr/`의 결정을 통해 정보를 얻은 코드베이스에서 심화 기회를 찾으세요.

  ```
  npx skills@latest add mattpocock/skills/improve-codebase-architecture
  ```

- **migrate-to-shoehorn** — `as` 타입 단언에서 @total-typescript/shoehorn으로 테스트 파일을 마이그레이션합니다.

  ```
  npx skills@latest add mattpocock/skills/migrate-to-shoehorn
  ```

- **scaffold-exercises** — 섹션, 문제, 솔루션 및 설명이 포함된 연습 디렉토리 구조를 만듭니다.

  ```
  npx skills@latest add mattpocock/skills/scaffold-exercises
  ```

## 툴링 및 설정

- **setup-pre-commit** — Lint-staged, Prettier, 타입 검사 및 테스트를 통해 Husky 사전 커밋 후크를 설정합니다.

  ```
  npx skills@latest add mattpocock/skills/setup-pre-commit
  ```

- **git-guardrails-claude-code** — 위험한 git 명령(push, reset --hard, clean 등)을 실행하기 전에 차단하도록 Claude Code 후크를 설정합니다.

  ```
  npx skills@latest add mattpocock/skills/git-guardrails-claude-code
  ```

## 글쓰기와 지식

- **write-a-skill** — 적절한 구조, 점진적 공개 및 번들 리소스를 통해 새로운 스킬을 만듭니다.

  ```
  npx skills@latest add mattpocock/skills/write-a-skill
  ```

- **edit-article** — 섹션 구조 조정, 명확성 향상, 간결한 문장을 통해 기사를 편집하고 개선합니다.

  ```
  npx skills@latest add mattpocock/skills/edit-article
  ```

- **ubiquitous-language** — 현재 대화에서 DDD 스타일 유비쿼터스 언어 용어집을 추출합니다.

  ```
  npx skills@latest add mattpocock/skills/ubiquitous-language
  ```

- **obsidian-vault** — 위키링크와 색인 노트를 사용하여 Obsidian Vault에서 노트를 검색, 생성 및 관리합니다.

  ```
  npx skills@latest add mattpocock/skills/obsidian-vault
  ```
