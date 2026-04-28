---
name: obsidian-vault
description: 위키링크와 색인 노트를 사용하여 Obsidian Vault에서 노트를 검색, 생성 및 관리하세요. 사용자가 Obsidian에서 메모를 찾고, 만들고, 정리하려고 할 때 사용합니다.
---

# 흑요석 금고

## 금고 위치

`/mnt/d/Obsidian Vault/AI Research/`

대부분 뿌리 수준에서 편평합니다.

## 명명 규칙

- **색인 참고사항**: 관련 주제 집계(예: `Ralph Wiggum Index.md`, `Skills Index.md`, `RAG Index.md`)
- **모든 음표 이름의 제목 케이스**
- 조직용 폴더가 없습니다. 대신 링크와 색인 메모를 사용하세요.

## 연결

- 흑요석 `[[wikilinks]]` 구문 사용: `[[Note Title]]`
- 하단의 종속성/관련 메모에 대한 메모 링크
- 색인 메모는 `[[wikilinks]]`의 목록일 뿐입니다.

## 워크플로

### 메모 검색

```bash
# Search by filename
find "/mnt/d/Obsidian Vault/AI Research/" -name "*.md" | grep -i "keyword"

# Search by content
grep -rl "keyword" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```

또는 Vault 경로에서 직접 Grep/Glob 도구를 사용하세요.

### 새 메모 만들기

1. 파일 이름에는 **제목 대소문자**를 사용하세요.
2. 학습 단위로 콘텐츠 작성(볼트 규칙에 따라)
3. 하단의 관련 메모에 `[[wikilinks]]`을 추가하세요.
4. 번호가 매겨진 시퀀스의 일부인 경우 계층적 번호 매기기 체계를 사용하세요.

### 관련 노트 찾기

백링크를 찾으려면 레포지토리 전체에서 `[[Note Title]]`을 검색하세요.

```bash
grep -rl "\\[\\[Note Title\\]\\]" "/mnt/d/Obsidian Vault/AI Research/"
```

### 색인 노트 찾기

```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "*Index*"
```
