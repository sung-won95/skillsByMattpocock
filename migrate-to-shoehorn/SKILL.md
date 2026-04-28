---
name: migrate-to-shoehorn
description: `as` 타입 단언의 테스트 파일을 @total-typescript/shoehorn으로 마이그레이션합니다. 사용자가 shoehorn을 언급하거나, 테스트에서 `as`을(를) 교체하려고 하거나, 부분 테스트 데이터가 필요한 경우에 사용하세요.
---

# 슈혼(Shoehorn)으로 마이그레이션

## 왜 shoehorn인가?

`shoehorn`을 사용하면 TypeScript를 만족스럽게 유지하면서 테스트에서 부분 데이터를 전달할 수 있습니다. `as` 어설션을 유형이 안전한 대안으로 대체합니다.

**테스트 코드만 해당.** 프로덕션 코드에서는 shoehorn을 사용하지 마세요.

테스트에서 `as` 관련 문제:

- 그것을 사용하지 않도록 훈련
- 대상 유형을 수동으로 지정해야 합니다.
- 의도적으로 잘못된 데이터에 대한 이중화(`as unknown as Type`)

## 설치

```bash
npm i @total-typescript/shoehorn
```

## 마이그레이션 패턴

### 필요한 속성이 거의 없는 대형 객체

이전:

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

이후:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → `fromPartial()`

이전:

```ts
getUser({ body: { id: "123" } } as Request);
```

이후:

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → `fromAny()`

이전:

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

이후:

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 각각을 사용하는 경우

| 기능        | 사용 사례                                           |
| --------------- | -------------------------------------------------- |
| `fromPartial()` | 여전히 유형 확인을 수행하는 부분 데이터 전달           |
| `fromAny()`     | 의도적으로 잘못된 데이터 전달(자동 완성 유지) |
| `fromExact()`   | 전체 객체 강제(나중에 fromPartial로 교체)    |

## 작업흐름

1. **요구사항 수집** - 사용자에게 질문:
   - 문제를 일으키는 `as` 어설션이 있는 테스트 파일은 무엇입니까?
   - 일부 속성만 중요한 대규모 개체를 다루고 있습니까?
   - 오류 테스트를 위해 의도적으로 잘못된 데이터를 전달해야 합니까?

2. **설치 및 마이그레이션**:
   - [ ] 설치: `npm i @total-typescript/shoehorn`
   - [ ] `as` 어설션이 포함된 테스트 파일 찾기: `grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] `as Type`을(를) `fromPartial()`(으)로 바꾸세요
   - [ ] `as unknown as Type`을(를) `fromAny()`(으)로 바꾸세요
   - [ ] `@total-typescript/shoehorn`에서 가져오기 추가
   - [ ] 타입 검사를 실행하여 확인하세요.
