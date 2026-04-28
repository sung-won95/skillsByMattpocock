---
name: setup-pre-commit
description: 현재 레포지토리에서 Lint-staged(Prettier), 타입 검사 및 테스트를 통해 Husky 사전 커밋 후크를 설정합니다. 사용자가 사전 커밋 후크를 추가하거나, Husky를 설정하거나, Lint-staged를 구성하거나, 커밋 시간 형식 지정/타입 검사/테스트를 추가하려는 경우에 사용합니다.
---

# 사전 커밋 후크 설정

## 이것이 설정하는 것

- **Husky** 사전 커밋 후크
- **lint-staged** 모든 준비된 파일에서 Prettier 실행
- **더 예쁜** 구성(누락된 경우)
- 사전 커밋 후크의 **typecheck** 및 **test** 스크립트

## 단계

### 1. 패키지 관리자 감지

`package-lock.json`(npm), `pnpm-lock.yaml`(pnpm), `yarn.lock`(yarn), `bun.lockb`(bun)을 확인하세요. 존재하는 것을 사용하십시오. 불분명한 경우 기본값은 npm입니다.

### 2. 종속성 설치

devDependency로 설치:

```
husky lint-staged prettier
```

### 3. Husky 초기화

```bash
npx husky init
```

그러면 `.husky/` 디렉터리가 생성되고 package.json에 `prepare: "husky"`이 추가됩니다.

### 4. `.husky/pre-commit` 생성

이 파일을 작성하세요(Husky v9+에는 shebang이 필요하지 않습니다):

```
npx lint-staged
npm run typecheck
npm run test
```

**적응**: `npm`을 감지된 패키지 관리자로 바꿉니다. 레포지토리에 package.json에 `typecheck` 또는 `test` 스크립트가 없으면 해당 줄을 생략하고 사용자에게 알립니다.

### 5. `.lintstagedrc` 생성

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. `.prettierrc` 생성(누락된 경우)

Prettier 구성이 없는 경우에만 생성하세요. 다음 기본값을 사용하십시오.

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 확인

- [ ] `.husky/pre-commit`이(가) 존재하며 실행 가능합니다.
- [ ] `.lintstagedrc`이 존재합니다
- [ ] package.json의 `prepare` 스크립트는 `"husky"`입니다.
- [ ] `prettier` 구성이 존재합니다.
- [ ] `npx lint-staged`을 실행하여 작동하는지 확인하세요.

### 8. 커밋

변경/생성된 모든 파일을 스테이징하고 메시지와 함께 커밋: `Add pre-commit hooks (husky + lint-staged + prettier)`

이는 새로운 사전 커밋 후크를 통해 실행됩니다. 이는 모든 것이 작동하는 좋은 연기 테스트입니다.

## 메모

- Husky v9+는 후크 파일에 shebang이 필요하지 않습니다.
- `prettier --ignore-unknown`은 Prettier가 구문 분석할 수 없는 파일(이미지 등)을 건너뜁니다.
- 사전 커밋은 먼저 린트 스테이지(빠른, 스테이지 전용)를 실행한 다음 전체 타입 검사 및 테스트를 실행합니다.
