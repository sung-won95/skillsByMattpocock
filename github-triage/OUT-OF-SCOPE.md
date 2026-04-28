# 범위를 벗어난 기술 자료

레포지토리의 `.out-of-scope/` 디렉터리에는 거부된 기능 요청의 영구 레코드가 저장됩니다. 이는 두 가지 목적으로 사용됩니다.

1. **기관적 기억** — 기능이 거부된 이유, 문제가 종결될 때 추론이 손실되지 않음
2. **중복 제거** — 이전 거부와 일치하는 새로운 문제가 발생하면 기술을 통해 다시 소송을 제기하는 대신 이전 결정을 표면화할 수 있습니다.

## 디렉토리 구조

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

이슈당이 아닌 **concept**당 하나의 파일입니다. 동일한 항목을 요청하는 여러 문제가 하나의 파일로 그룹화됩니다.

## 파일 형식

파일은 편안하고 읽기 쉬운 스타일로 작성되어야 합니다. 데이터베이스 항목이라기보다는 짧은 디자인 문서에 더 가깝습니다. 단락, 코드 샘플 및 예제를 사용하여 처음 접하는 사람에게 추론을 명확하고 유용하게 만듭니다.

```markdown
# Dark Mode

This project does not support dark mode or user-facing theming.

## Why this is out of scope

The rendering pipeline assumes a single color palette defined in
`ThemeConfig`. Supporting multiple themes would require:

- A theme context provider wrapping the entire component tree
- Per-component theme-aware style resolution
- A persistence layer for user theme preferences

This is a significant architectural change that doesn't align with the
project's focus on content authoring. Theming is a concern for downstream
consumers who embed or redistribute the output.

```ts
// 현재 ThemeConfig 인터페이스는 런타임 전환용으로 설계되지 않았습니다.
인터페이스 ThemeConfig {
  색상: ColorPalette; // 단일 팔레트, 빌드 시 해결됨
  글꼴: FontStack;
}
```

## Prior requests

- #42 — "Add dark mode support"
- #87 — "Night theme for accessibility"
- #134 — "Dark theme option"
```

### 파일 이름 지정

컨셉에 대해 짧고 설명이 포함된 케밥 케이스 이름(`dark-mode.md`, `plugin-system.md`, `graphql-api.md`)을 사용하세요. 이름은 디렉터리를 탐색하는 사람이 파일을 열지 않고도 거부된 내용을 이해할 수 있을 만큼 충분히 인식 가능해야 합니다.

### 이유를 적는다

그 이유는 실질적인 것이어야 합니다. "우리는 이것을 원하지 않습니다"가 아니라 그 이유입니다. 좋은 이유 참조:

- 프로젝트 범위 또는 철학("이 프로젝트는 X에 중점을 두고 있으며 테마 지정은 후속 문제입니다.")
- 기술적 제약("이를 지원하려면 Y가 필요하며 이는 Z 아키텍처와 충돌함")
- 전략적 결정("우리는 B 대신 A를 사용하기로 결정했습니다. 왜냐하면...")

이유는 내구성이 있어야합니다. 일시적인 상황("지금은 너무 바빠요")을 언급하지 마세요. 이는 실제 거부가 아니라 연기입니다.

## `.out-of-scope/` 확인 시기

분류(1단계: 컨텍스트 수집) 중에 `.out-of-scope/`의 모든 파일을 읽습니다. 새로운 문제를 평가할 때:

- 요청이 기존 범위 외 개념과 일치하는지 확인하세요.
- 일치는 키워드가 아닌 개념 유사성에 따른 것입니다. "night theme"은 `dark-mode.md`과 일치합니다.
- 일치하는 항목이 있으면 관리자에게 다음과 같이 알립니다. "이것은 `.out-of-scope/dark-mode.md`과 유사합니다. 이전에 [이유] 때문에 이를 거부했습니다. 아직도 같은 생각을 하시나요?"

관리자는 다음을 수행할 수 있습니다.

- **확인** — 새 이슈가 기존 파일의 "이전 요청" 목록에 추가된 후 닫힙니다.
- **재고려** — 범위를 벗어난 파일이 삭제되거나 업데이트되고 문제는 일반적인 분류를 통해 진행됩니다.
- **동의하지 않음** — 문제가 관련되어 있지만 뚜렷이 구분되어 일반적인 분류를 진행합니다.

## `.out-of-scope/`에 쓸 시기

**enhancement**(버그 아님)이 `wontfix`로 거부되는 경우에만 해당됩니다. 흐름:

1. 유지관리자가 기능 요청이 범위를 벗어났다고 결정합니다.
2. 일치하는 `.out-of-scope/` 파일이 이미 존재하는지 확인하세요.
3. 그렇다면: "이전 요청" 목록에 새 문제를 추가합니다.
4. 아니요인 경우: 개념 이름, 결정, 이유 및 첫 번째 이전 요청이 포함된 새 파일을 만듭니다.
5. 문제에 대한 결정을 설명하고 `.out-of-scope/` 파일을 언급하는 댓글을 게시하세요.
6. `wontfix` 라벨 문제를 종료하세요.

## 범위를 벗어난 파일 업데이트 또는 제거

관리자가 이전에 거부한 개념에 대해 마음을 바꾼 경우:

- `.out-of-scope/` 파일 삭제
- 이 기술은 오래된 문제를 다시 열 필요가 없습니다. 이는 역사적 기록입니다.
- 재검토를 촉발한 새로운 문제는 일반적인 분류를 통해 진행됩니다.
