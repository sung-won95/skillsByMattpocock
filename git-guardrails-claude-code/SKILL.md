---
name: git-guardrails-claude-code
description: 위험한 git 명령(push, reset --hard, clean, branch -D 등)을 실행하기 전에 차단하도록 Claude Code 후크를 설정하세요. 사용자가 파괴적인 Git 작업을 방지하거나 Git 안전 후크를 추가하거나 Claude Code에서 Git 푸시/재설정을 차단하려는 경우에 사용합니다.
---

# Git Guardrails 설정

Claude가 실행하기 전에 위험한 git 명령을 가로채고 차단하는 PreToolUse 후크를 설정합니다.

## 차단되는 항목

- `git push`(`--force`을 포함한 모든 변형)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

차단되면 Claude는 이러한 명령에 액세스할 수 있는 권한이 없다는 메시지를 보게 됩니다.

## 단계

### 1. 범위를 물어보세요

사용자에게 질문: **이 프로젝트에만**(`.claude/settings.json`) 설치하시겠습니까, 아니면 **모든 프로젝트**(`~/.claude/settings.json`)에 설치하시겠습니까?

### 2. 후크 스크립트 복사

번들 스크립트는 [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)에 있습니다.

범위에 따라 대상 위치에 복사합니다.

- **프로젝트**: `.claude/hooks/block-dangerous-git.sh`
- **전역**: `~/.claude/hooks/block-dangerous-git.sh`

`chmod +x`을(를) 사용하여 실행 가능하게 만드세요.

### 3. 설정에 후크 추가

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

설정 파일이 이미 존재하는 경우 후크를 기존 `hooks.PreToolUse` 배열에 병합합니다. 다른 설정을 덮어쓰지 마십시오.

### 4. 맞춤 제작에 대해 문의하세요

사용자가 차단 목록에 패턴을 추가하거나 제거하기를 원하는지 묻습니다. 그에 따라 복사된 스크립트를 편집합니다.

### 5. 확인

빠른 테스트 실행:

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

코드 2로 종료하고 BLOCKED 메시지를 stderr에 인쇄해야 합니다.
