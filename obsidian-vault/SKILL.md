---
name: obsidian-vault
description: 위키링크와 인덱스 노트를 사용해 Obsidian 볼트에서 노트를 검색, 생성, 관리합니다. 사용자가 Obsidian에서 노트를 찾거나 만들거나 정리하려 할 때 사용하세요.
---

# Obsidian 볼트

## 볼트 위치

`/mnt/d/Obsidian Vault/AI Research/`

대부분 루트 수준에 평평하게 놓여 있습니다.

## 명명 규칙

- **인덱스 노트**: 관련 주제 모음(예: `Ralph Wiggum Index.md`, `Skills Index.md`, `RAG Index.md`)
- **모든 노트 이름은 Title Case**
- 조직용 폴더가 없습니다. 대신 링크와 색인 메모를 사용하세요.

## 연결

- Obsidian `[[wikilinks]]` 구문 사용: `[[Note Title]]`
- 하단에 의존/관련 노트 링크 추가
- 인덱스 노트는 `[[wikilinks]]` 목록일 뿐입니다.

## 워크플로

### 메모 검색

```bash
# Search by filename
find "/mnt/d/Obsidian Vault/AI Research/" -name "*.md" | grep -i "keyword"

# Search by content
grep -rl "keyword" "/mnt/d/Obsidian Vault/AI Research/" --include="*.md"
```

또는 볼트 경로에서 직접 Grep/Glob 도구를 사용하세요.

### 새 메모 만들기

1. 파일 이름에는 **제목 대소문자**를 사용하세요.
2. 학습 단위로 콘텐츠 작성(볼트 규칙에 따라)
3. 하단의 관련 노트에 `[[wikilinks]]`를 추가하세요.
4. 번호가 매겨진 시퀀스의 일부인 경우 계층적 번호 매기기 체계를 사용하세요.

### 관련 노트 찾기

백링크를 찾으려면 볼트 전체에서 `[[Note Title]]`을 검색하세요.

```bash
grep -rl "\\[\\[Note Title\\]\\]" "/mnt/d/Obsidian Vault/AI Research/"
```

### 색인 노트 찾기

```bash
find "/mnt/d/Obsidian Vault/AI Research/" -name "*Index*"
```
