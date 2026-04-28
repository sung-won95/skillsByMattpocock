# Out-of-Scope 지식 베이스

레포지토리의 `.out-of-scope/` 디렉터리에는 거부된 기능 요청에 대한 영구 기록이 저장됩니다. 이 기록은 두 가지 목적을 가집니다.

1. **조직적 기억** — 이슈가 닫힌 뒤에도 기능이 거부된 이유를 잃어버리지 않습니다.
2. **중복 제거** — 이전 거부와 같은 개념의 새 이슈가 들어오면, 다시 논쟁하지 않고 이전 결정을 보여줄 수 있습니다.

## 디렉터리 구조

```
.out-of-scope/
├── dark-mode.md
├── plugin-system.md
└── graphql-api.md
```

이슈당 하나가 아니라 **개념**당 하나의 파일을 둡니다. 같은 것을 요청하는 여러 이슈는 하나의 파일 아래에 묶습니다.

## 파일 형식

파일은 편하고 읽기 쉬운 스타일로 작성해야 합니다. 데이터베이스 항목보다는 짧은 설계 문서에 가깝습니다. 단락, 코드 샘플, 예시를 사용해 처음 읽는 사람도 이유를 명확히 이해할 수 있게 하세요.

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
interface ThemeConfig {
  colors: ColorPalette; // 단일 팔레트, 빌드 시 해결됨
  fonts: FontStack;
}
```

## Prior requests

- #42 — "Add dark mode support"
- #87 — "Night theme for accessibility"
- #134 — "Dark theme option"
```

### 파일 이름 지정

개념을 설명하는 짧은 kebab-case 이름(`dark-mode.md`, `plugin-system.md`, `graphql-api.md`)을 사용하세요. 디렉터리를 훑어보는 사람이 파일을 열지 않고도 무엇이 거부되었는지 알아볼 수 있어야 합니다.

### 이유 작성

이유는 실질적이어야 합니다. "우리는 이걸 원하지 않는다"가 아니라 왜 그런지 설명해야 합니다. 좋은 이유는 다음을 언급합니다.

- 프로젝트 범위 또는 철학("이 프로젝트는 X에 집중하며 테마 지정은 downstream 관심사입니다.")
- 기술적 제약("이를 지원하려면 Y가 필요하고, 이는 Z 아키텍처와 충돌합니다.")
- 전략적 결정("우리는 B 대신 A를 사용하기로 결정했습니다. 왜냐하면...")

이유는 오래 유지될 수 있어야 합니다. 일시적인 상황("지금은 너무 바쁩니다")을 언급하지 마세요. 그런 것은 실제 거부가 아니라 연기입니다.

## `.out-of-scope/` 확인 시기

triage(1단계: 맥락 수집) 중에 `.out-of-scope/`의 모든 파일을 읽습니다. 새 이슈를 평가할 때:

- 요청이 기존 out-of-scope 개념과 일치하는지 확인하세요.
- 일치는 키워드가 아니라 개념 유사성으로 판단합니다. "night theme"은 `dark-mode.md`와 일치합니다.
- 일치하는 항목이 있으면 유지관리자에게 알립니다. "이것은 `.out-of-scope/dark-mode.md`와 유사합니다. 이전에는 [이유] 때문에 거부했습니다. 아직도 같은 생각이신가요?"

유지관리자는 다음 중 하나를 선택할 수 있습니다.

- **확인** — 새 이슈를 기존 파일의 "Prior requests" 목록에 추가한 뒤 닫습니다.
- **재고려** — out-of-scope 파일을 삭제하거나 업데이트하고, 이슈는 일반 triage를 진행합니다.
- **동의하지 않음** — 이슈가 관련은 있지만 별개의 요청이라면 일반 triage를 진행합니다.

## `.out-of-scope/`에 쓸 시기

**enhancement**(버그 아님)이 `wontfix`로 거부되는 경우에만 기록합니다. 흐름:

1. 유지관리자가 기능 요청이 범위를 벗어났다고 결정합니다.
2. 일치하는 `.out-of-scope/` 파일이 이미 존재하는지 확인하세요.
3. 있으면 새 이슈를 "Prior requests" 목록에 추가합니다.
4. 없으면 개념 이름, 결정, 이유, 첫 번째 prior request를 포함한 새 파일을 만듭니다.
5. 이슈에 결정을 설명하고 `.out-of-scope/` 파일을 언급하는 댓글을 게시하세요.
6. `wontfix` 라벨을 붙이고 이슈를 닫습니다.

## Out-of-Scope 파일 업데이트 또는 제거

유지관리자가 이전에 거부한 개념에 대해 마음을 바꾼 경우:

- `.out-of-scope/` 파일을 삭제합니다.
- 스킬은 오래된 이슈를 다시 열 필요가 없습니다. 그것들은 역사적 기록입니다.
- 재검토를 촉발한 새 이슈는 일반 triage를 진행합니다.
