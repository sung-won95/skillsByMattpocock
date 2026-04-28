# 실제 엔지니어를 위한 에이전트 스킬

바이브 코딩이 아니라 실제 엔지니어링을 할 때 제가 매일 사용하는 에이전트 스킬입니다.

이 스킬들의 변경 사항과 새로 만드는 스킬을 계속 받아보고 싶다면, 제 뉴스레터에서 약 6만 명의 다른 개발자들과 함께하실 수 있습니다.

[Sign Up To The Newsletter](https://www.aihero.dev/s/skills-newsletter)

## 기획 및 디자인

이 스킬들은 코드를 작성하기 전에 문제를 충분히 생각하는 데 도움을 줍니다.

- **to-prd** — 현재 대화 맥락을 PRD로 변환해 GitHub 이슈로 제출합니다. 별도의 인터뷰 없이 이미 논의한 내용을 종합합니다.

  ```
  npx skills@latest add mattpocock/skills/to-prd
  ```

- **to-issues** — 계획, 사양, PRD를 수직 슬라이스 단위의 독립적인 GitHub 이슈로 나눕니다.

  ```
  npx skills@latest add mattpocock/skills/to-issues
  ```

- **grill-me** — 의사 결정 트리의 모든 분기가 정리될 때까지 계획이나 설계를 집요하게 질문받습니다.

  ```
  npx skills@latest add mattpocock/skills/grill-me
  ```

- **design-an-interface** — 병렬 서브에이전트를 사용해 한 모듈에 대한 완전히 다른 여러 인터페이스 설계를 생성합니다.

  ```
  npx skills@latest add mattpocock/skills/design-an-interface
  ```

- **request-refactor-plan** — 사용자 인터뷰를 바탕으로 작은 커밋 단위의 상세한 리팩터링 계획을 만들고 GitHub 이슈로 제출합니다.

  ```
  npx skills@latest add mattpocock/skills/request-refactor-plan
  ```

## 개발

이 스킬들은 코드를 작성하고, 리팩터링하고, 수정하는 데 도움을 줍니다.

- **tdd** — RED-GREEN-REFACTOR 루프를 사용하는 테스트 주도 개발입니다. 한 번에 하나의 수직 슬라이스씩 기능을 만들거나 버그를 수정합니다.

  ```
  npx skills@latest add mattpocock/skills/tdd
  ```

- **triage-issue** — 코드베이스를 탐색해 버그를 조사하고, 근본 원인을 찾은 뒤, TDD 기반 수정 계획을 GitHub 이슈로 제출합니다.

  ```
  npx skills@latest add mattpocock/skills/triage-issue
  ```

- **improve-codebase-architecture** — `CONTEXT.md`의 도메인 언어와 `docs/adr/`의 결정을 참고해 코드베이스에서 모듈을 더 깊게 만들 기회를 찾습니다.

  ```
  npx skills@latest add mattpocock/skills/improve-codebase-architecture
  ```

- **migrate-to-shoehorn** — 테스트 파일의 `as` 타입 단언을 @total-typescript/shoehorn으로 마이그레이션합니다.

  ```
  npx skills@latest add mattpocock/skills/migrate-to-shoehorn
  ```

- **scaffold-exercises** — 섹션, 문제, 해답, 설명 문서를 갖춘 연습용 디렉터리 구조를 만듭니다.

  ```
  npx skills@latest add mattpocock/skills/scaffold-exercises
  ```

## 툴링 및 설정

- **setup-pre-commit** — lint-staged, Prettier, 타입 검사, 테스트를 실행하는 Husky pre-commit 훅을 설정합니다.

  ```
  npx skills@latest add mattpocock/skills/setup-pre-commit
  ```

- **git-guardrails-claude-code** — 위험한 git 명령(push, reset --hard, clean 등)이 실행되기 전에 차단하도록 Claude Code 훅을 설정합니다.

  ```
  npx skills@latest add mattpocock/skills/git-guardrails-claude-code
  ```

## 글쓰기와 지식

- **write-a-skill** — 적절한 구조, 점진적 공개, 번들 리소스를 갖춘 새 스킬을 만듭니다.

  ```
  npx skills@latest add mattpocock/skills/write-a-skill
  ```

- **edit-article** — 섹션 구조를 다시 잡고, 명확성을 높이고, 문장을 다듬어 글을 편집하고 개선합니다.

  ```
  npx skills@latest add mattpocock/skills/edit-article
  ```

- **ubiquitous-language** — 현재 대화에서 DDD 스타일의 유비쿼터스 언어 용어집을 추출합니다.

  ```
  npx skills@latest add mattpocock/skills/ubiquitous-language
  ```

- **obsidian-vault** — 위키링크와 인덱스 노트를 사용해 Obsidian 볼트의 노트를 검색, 생성, 관리합니다.

  ```
  npx skills@latest add mattpocock/skills/obsidian-vault
  ```
