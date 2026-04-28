# 딥 모듈

"A Philosophy of Software Design"에서:

**딥 모듈** = 작은 인터페이스 + 많은 구현

```
┌─────────────────────┐
│   Small Interface   │  ← Few methods, simple params
├─────────────────────┤
│                     │
│                     │
│  Deep Implementation│  ← Complex logic hidden
│                     │
│                     │
└─────────────────────┘
```

**섈로우 모듈** = 큰 인터페이스 + 얕은 구현(피해야 함)

```
┌─────────────────────────────────┐
│       Large Interface           │  ← Many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← Just passes through
└─────────────────────────────────┘
```

인터페이스를 설계할 때 다음을 물어보세요.

- 메서드 수를 줄일 수 있나요?
- 매개변수를 단순화할 수 있나요?
- 내부에 더 많은 복잡성을 숨길 수 있나요?
