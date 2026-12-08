# 과제관리 안내 페이지 (GitHub Pages 템플릿)

## 파일 구성
| 파일 | 역할 | 수정 빈도 |
|---|---|---|
| `data.js` | 공지·자료·일정·컨소시엄 내용 | **수시로 (이것만 고치면 됨)** |
| `index.html` | 화면 디자인·동작 | 거의 없음 |
| `files/` | 첨부할 PDF 등 (공개돼도 되는 것만) | 필요 시 |

## 처음 올리기 (웹 브라우저만으로)
1. github.com 가입 → 우측 상단 `+` → **New repository**
2. 이름 입력(예: `rnd-hub`), **Public** 선택 → Create
3. **uploading an existing file** 클릭 → 이 폴더의 파일 전체를 끌어다 놓기 → **Commit changes**
4. 저장소 **Settings → Pages** → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save
5. 1~2분 뒤 `https://계정명.github.io/rnd-hub/` 로 접속

## 공지 하나 추가하기
1. 저장소에서 `data.js` 클릭 → 연필(✏️) 아이콘
2. `notices: [` 바로 아래에 기존 공지 블록 `{ ... },` 하나를 복사해 붙여넣고 내용 수정
3. **Commit changes** → 1분 내 사이트 반영

## 주의
- GitHub Pages 사이트는 주소만 알면 **누구나 볼 수 있습니다.**
  평가자료·개인정보·내부 공문은 `files/`에 올리지 말고, 접근권한이 걸린 공유드라이브 링크로 연결하세요.
- 쉼표(,)나 따옴표가 빠지면 화면이 비어 보입니다 → 직전에 고친 부분을 확인하세요.
