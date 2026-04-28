---
name: git-guardrails-claude-code
description: 위험한 git 명령(push, reset --hard, clean, branch -D 등)이 실행되기 전에 차단하도록 Claude Code 훅을 설정합니다. 사용자가 파괴적인 Git 작업을 막거나, Git 안전 훅을 추가하거나, Claude Code에서 Git push/reset을 차단하려 할 때 사용하세요.
---

# Git Guardrails 설정

Claude가 실행하기 전에 위험한 git 명령을 가로채 차단하는 PreToolUse 훅을 설정합니다.

## 차단되는 항목

- `git push`(`--force`를 포함한 모든 변형)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

차단되면 Claude는 이러한 명령에 액세스할 수 있는 권한이 없다는 메시지를 보게 됩니다.

## 단계

### 1. 범위를 물어보세요

사용자에게 질문: **이 프로젝트에만**(`.claude/settings.json`) 설치하시겠습니까, 아니면 **모든 프로젝트**(`~/.claude/settings.json`)에 설치하시겠습니까?

### 2. 훅 스크립트 복사

번들 스크립트는 [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)에 있습니다.

범위에 따라 대상 위치에 복사합니다.

- **프로젝트**: `.claude/hooks/block-dangerous-git.sh`
- **전역**: `~/.claude/hooks/block-dangerous-git.sh`

`chmod +x`를 사용해 실행 가능하게 만드세요.

### 3. 설정에 훅 추가

적절한 설정 파일에 추가합니다.

**프로젝트**(`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**전역**(`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

설정 파일이 이미 존재하면 훅을 기존 `hooks.PreToolUse` 배열에 병합합니다. 다른 설정을 덮어쓰지 마세요.

### 4. 커스터마이징 여부 확인

사용자가 차단 목록에 패턴을 추가하거나 제거하기를 원하는지 묻습니다. 답에 따라 복사된 스크립트를 편집합니다.

### 5. 확인

빠른 테스트 실행:

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

exit code 2로 종료하고 `BLOCKED` 메시지를 stderr에 출력해야 합니다.
