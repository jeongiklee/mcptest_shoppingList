# 🛒 mcptest_shoppingList

Claude Code + MCP 학습용으로 제작한 간단한 쇼핑 리스트 웹 앱입니다.
외부 의존성 없는 단일 HTML 파일로, 브라우저에서 바로 실행됩니다.

## ✨ 기능

- 아이템 추가 (`추가` 버튼 또는 `Enter` 키)
- 아이템 체크 / 체크 해제 (취소선 표시)
- 개별 삭제 (`×` 버튼)
- 완료된 항목 일괄 삭제
- 전체 / 완료 개수 통계 표시
- `localStorage` 자동 저장 (새로고침해도 유지)

## 🚀 실행 방법

### 방법 1 — 더블클릭

`index.html` 파일을 파일 탐색기에서 더블클릭하면 기본 브라우저에서 바로 열립니다.

### 방법 2 — 로컬 HTTP 서버

```bash
python -m http.server 8765
# 브라우저에서 http://localhost:8765/index.html 접속
```

## 🛠️ 기술 스택

- 순수 **HTML / CSS / JavaScript** (외부 라이브러리 0)
- 데이터 영속화: `localStorage`
- 모던 UI: 그라데이션 배경, 라운드 카드, 호버 인터랙션

## 📁 저장소 구성

```
mcptest_shoppingList/
├── index.html                  # 메인 앱 (단일 파일)
├── README.md                   # 본 문서
├── docs/
│   ├── 1_shoppingListApp_start.md   # 개발 시작 기록
│   ├── 2_playwrightMCP_test.md      # Playwright MCP 자동 테스트 보고서
│   └── screenshots/                  # 테스트 스크린샷 5종
```

## 🧪 테스트

Playwright MCP로 자동 테스트를 수행했으며, **5개 시나리오 전부 PASS**입니다.
자세한 내용은 [`docs/2_playwrightMCP_test.md`](docs/2_playwrightMCP_test.md) 참고.

| # | 시나리오 | 결과 |
|---|---|---|
| 1 | 초기 UI / 빈 상태 | ✅ |
| 2 | 아이템 추가 (버튼·Enter·빈 입력 차단) | ✅ |
| 3 | 체크 토글 + 통계 동기화 | ✅ |
| 4 | 개별 / 일괄 삭제 | ✅ |
| 5 | localStorage 영속화 | ✅ |

## 🧭 다음 단계 아이디어

- 카테고리 분류 (식료품, 생활용품 등)
- 수량 입력
- 우선순위 정렬 / 드래그 정렬
- 다크 모드
- PWA 변환

---

제작: 2026-05-21 · Claude Code (Opus 4.7) + MCP (Playwright, GitHub)
