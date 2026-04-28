# 에이전트 브리핑 작성

에이전트 브리핑은 GitHub 이슈가 `ready-for-agent`로 이동될 때 게시되는 구조화된 댓글입니다. AFK 에이전트가 작업할 수 있는 권위 있는 사양입니다. 원래 이슈 본문과 토론은 맥락이고, 에이전트 브리핑은 계약입니다.

## 원칙

### 정밀도보다 내구성

이슈는 며칠 또는 몇 주 동안 `ready-for-agent`에 머물 수 있습니다. 그 사이 코드베이스는 바뀝니다. 파일 이름이 바뀌거나 이동되거나 리팩터링되어도 유용하게 유지되도록 브리핑을 작성하세요.

- **하세요:** 인터페이스, 타입, 동작 계약을 설명하세요.
- **하세요:** 에이전트가 찾거나 수정해야 하는 특정 타입, 함수 시그니처, 설정 형태를 지정하세요.
- **하지 마세요:** 파일 경로를 참조하지 마세요. 쉽게 낡습니다.
- **하지 마세요:** 줄 번호를 참조하지 마세요.
- **현재 구현 구조가 동일하게 유지될 것이라고 가정하지 마세요**

### 절차가 아닌 행동

시스템을 **어떻게** 구현할지가 아니라 시스템이 **무엇을** 해야 하는지 설명하세요. 에이전트는 코드베이스를 새로 탐색하고 자체 구현 결정을 내립니다.

- **좋음:** "`SkillConfig` 타입은 `CronExpression` 타입의 선택적 `schedule` 필드를 허용해야 합니다."
- **나쁨:** "src/types/skill.ts를 열고 42행에 일정 필드를 추가하세요."
- **좋음:** "사용자가 인수 없이 `/triage`을 실행하면 주의가 필요한 이슈에 대한 요약이 표시됩니다."
- **나쁨:** "메인 핸들러 함수에 스위치 문을 추가합니다."

### 완전한 승인 기준

에이전트는 작업이 언제 완료되었는지 알아야 합니다. 모든 에이전트 브리핑에는 구체적이고 테스트 가능한 승인 기준이 있어야 합니다. 각 기준은 독립적으로 검증 가능해야 합니다.

- **좋음:** "`gh issue list --label needs-triage`를 실행하면 초기 분류를 거친 이슈가 반환됩니다."
- **나쁨:** "분류가 올바르게 작동해야 합니다."

### 명시적인 범위 경계

범위를 벗어나는 내용을 명시하세요. 이렇게 하면 에이전트가 불필요하게 범위를 넓히거나 인접 기능을 임의로 가정하는 것을 막을 수 있습니다.

## 템플릿

```markdown
## Agent Brief

**Category:** bug / enhancement
**Summary:** one-line description of what needs to happen

**Current behavior:**
Describe what happens now. For bugs, this is the broken behavior.
For enhancements, this is the status quo the feature builds on.

**Desired behavior:**
Describe what should happen after the agent's work is complete.
Be specific about edge cases and error conditions.

**Key interfaces:**
- `TypeName` — what needs to change and why
- `functionName()` return type — what it currently returns vs what it should return
- Config shape — any new configuration options needed

**Acceptance criteria:**
- [ ] Specific, testable criterion 1
- [ ] Specific, testable criterion 2
- [ ] Specific, testable criterion 3

**Out of scope:**
- Thing that should NOT be changed or addressed in this issue
- Adjacent feature that might seem related but is separate
```

## 예

### 좋은 에이전트 브리핑(버그)

```markdown
## Agent Brief

**Category:** bug
**Summary:** Skill description truncation drops mid-word, producing broken output

**Current behavior:**
When a skill description exceeds 1024 characters, it is truncated at exactly
1024 characters regardless of word boundaries. This produces descriptions
that end mid-word (e.g. "Use when the user wants to confi").

**Desired behavior:**
Truncation should break at the last word boundary before 1024 characters
and append "..." to indicate truncation.

**Key interfaces:**
- The `SkillMetadata` type's `description` field — no type change needed,
  but the validation/processing logic that populates it needs to respect
  word boundaries
- Any function that reads SKILL.md frontmatter and extracts the description

**Acceptance criteria:**
- [ ] Descriptions under 1024 chars are unchanged
- [ ] Descriptions over 1024 chars are truncated at the last word boundary
      before 1024 chars
- [ ] Truncated descriptions end with "..."
- [ ] The total length including "..." does not exceed 1024 chars

**Out of scope:**
- Changing the 1024 char limit itself
- Multi-line description support
```

### 좋은 에이전트 브리핑(개선)

```markdown
## Agent Brief

**Category:** enhancement
**Summary:** Add `.out-of-scope/` directory support for tracking rejected feature requests

**Current behavior:**
When a feature request is rejected, the issue is closed with a `wontfix` label
and a comment. There is no persistent record of the decision or reasoning.
Future similar requests require the maintainer to recall or search for the
prior discussion.

**Desired behavior:**
Rejected feature requests should be documented in `.out-of-scope/<concept>.md`
files that capture the decision, reasoning, and links to all issues that
requested the feature. When triaging new issues, these files should be
checked for matches.

**Key interfaces:**
- Markdown file format in `.out-of-scope/` — each file should have a
  `# Concept Name` heading, a `**Decision:**` line, a `**Reason:**` line,
  and a `**Prior requests:**` list with issue links
- The triage workflow should read all `.out-of-scope/*.md` files early
  and match incoming issues against them by concept similarity

**Acceptance criteria:**
- [ ] Closing a feature as wontfix creates/updates a file in `.out-of-scope/`
- [ ] The file includes the decision, reasoning, and link to the closed issue
- [ ] If a matching `.out-of-scope/` file already exists, the new issue is
      appended to its "Prior requests" list rather than creating a duplicate
- [ ] During triage, existing `.out-of-scope/` files are checked and surfaced
      when a new issue matches a prior rejection

**Out of scope:**
- Automated matching (human confirms the match)
- Reopening previously rejected features
- Bug reports (only enhancement rejections go to `.out-of-scope/`)
```

### 잘못된 에이전트 브리핑

```markdown
## Agent Brief

**Summary:** Fix the triage bug

**What to do:**
The triage thing is broken. Look at the main file and fix it.
The function around line 150 has the issue.

**Files to change:**
- src/triage/handler.ts (line 150)
- src/types.ts (line 42)
```

이는 다음과 같은 이유로 좋지 않습니다.
- 카테고리 없음
- 모호한 설명("triage가 고장났습니다")
- 오래될 파일 경로와 줄 번호를 참조합니다.
- 승인 기준 없음
- 범위 경계 없음
- 현재 동작과 원하는 동작에 대한 설명이 없습니다.
