# Lunchtime Docs

Lunchtime에서 제공하는 앱의 법률·지원 문서(개인정보처리방침, 이용약관 등)를 모아둔 공개 저장소입니다.

## 게시 주소

GitHub Pages로 자동 호스팅됩니다.
- 랜딩: `https://jungo017.github.io/lunchtime-docs/`
- 앱별 문서: `https://jungo017.github.io/lunchtime-docs/apps/{app-slug}/{page}.html`

## 구조

```
lunchtime-docs/
├── index.html                ← 앱 목록 랜딩
├── assets/
│   └── style.css             ← 공통 스타일
├── apps/
│   └── {app-slug}/
│       ├── index.html        ← 앱별 문서 메뉴
│       ├── privacy-policy.html
│       ├── terms.html        ← (선택)
│       └── support.html      ← (선택)
└── _templates/
    └── privacy-policy.template.html
```

## 새 앱 추가하는 방법

1. `apps/{app-slug}/` 폴더 생성
2. `_templates/privacy-policy.template.html`을 복사
3. 아래 플레이스홀더 치환:
   - `{{APP_NAME}}` — 앱 한국어 이름
   - `{{EFFECTIVE_DATE}}` — 시행일 (YYYY-MM-DD)
   - `{{EXTRA_NO_COLLECTION_ITEMS}}` — 수집하지 않는 추가 항목
   - `{{DATA_PROCESSING_DESCRIPTION}}` — 로컬 저장 방식 설명
   - `{{PERMISSIONS_LIST}}` — 사용 권한 목록
   - `{{CONTACT_EMAIL}}` — 문의 이메일
4. 루트 `index.html`의 앱 목록에 링크 추가
5. 커밋 & 푸시 → 몇 분 후 Pages 반영

## 연락처

jungozzim@gmail.com
