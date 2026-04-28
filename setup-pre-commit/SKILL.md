---
name: setup-pre-commit
description: 현재 레포지토리에 lint-staged(Prettier), 타입 검사, 테스트를 실행하는 Husky pre-commit 훅을 설정합니다. 사용자가 pre-commit 훅을 추가하거나, Husky를 설정하거나, lint-staged를 구성하거나, 커밋 시 포맷팅/타입 검사/테스트를 추가하려 할 때 사용하세요.
---

# Pre-Commit 훅 설정

## 이것이 설정하는 것

- **Husky** pre-commit 훅
- staged 파일 전체에 **lint-staged**로 Prettier 실행
- **Prettier** 설정(없는 경우)
- pre-commit 훅에서 **typecheck** 및 **test** 스크립트 실행

## 단계

### 1. 패키지 관리자 감지

`package-lock.json`(npm), `pnpm-lock.yaml`(pnpm), `yarn.lock`(yarn), `bun.lockb`(bun)을 확인하세요. 존재하는 패키지 매니저를 사용합니다. 불분명하면 npm을 기본값으로 삼습니다.

### 2. 종속성 설치

devDependency로 설치:

```
husky lint-staged prettier
```

### 3. Husky 초기화

```bash
npx husky init
```

그러면 `.husky/` 디렉터리가 생성되고 package.json에 `prepare: "husky"`가 추가됩니다.

### 4. `.husky/pre-commit` 생성

이 파일을 작성하세요(Husky v9+에는 shebang이 필요하지 않습니다):

```
npx lint-staged
npm run typecheck
npm run test
```

**조정**: `npm`을 감지한 패키지 매니저로 바꿉니다. 레포지토리의 package.json에 `typecheck` 또는 `test` 스크립트가 없으면 해당 줄을 생략하고 사용자에게 알립니다.

### 5. `.lintstagedrc` 생성

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. `.prettierrc` 생성(누락된 경우)

Prettier 설정이 없는 경우에만 생성하세요. 다음 기본값을 사용합니다.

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

- [ ] `.husky/pre-commit`이 존재하며 실행 가능합니다.
- [ ] `.lintstagedrc`이 존재합니다
- [ ] package.json의 `prepare` 스크립트는 `"husky"`입니다.
- [ ] `prettier` 구성이 존재합니다.
- [ ] `npx lint-staged`을 실행하여 작동하는지 확인하세요.

### 8. 커밋

변경/생성된 모든 파일을 스테이징하고 메시지와 함께 커밋: `Add pre-commit hooks (husky + lint-staged + prettier)`

이 커밋은 새 pre-commit 훅을 통과하게 됩니다. 모든 것이 작동하는지 확인하는 좋은 smoke test입니다.

## 메모

- Husky v9+는 훅 파일에 shebang이 필요하지 않습니다.
- `prettier --ignore-unknown`은 Prettier가 구문 분석할 수 없는 파일(이미지 등)을 건너뜁니다.
- pre-commit은 먼저 lint-staged(빠름, staged 파일만)를 실행한 다음 전체 타입 검사와 테스트를 실행합니다.
