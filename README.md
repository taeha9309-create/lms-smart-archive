# LMS Smart Archive

강남대학교 e-campus의 강의 자료를 **과목 → 주차 → 파일** 구조로 모아 보는 Chrome 확장프로그램 프로토타입입니다.

## 동작

1. 강의 페이지(`ecampus.kangnam.ac.kr/course/view.php`)를 열면 콘텐츠 스크립트가 과목명, 주차, 자료 링크를 읽습니다.
2. 읽은 내용을 `chrome.storage.local`에 저장합니다.
3. 확장프로그램 팝업에서 주차별 자료를 열고, 과목을 검색합니다.

## 권한

| 권한 | 이유 |
|---|---|
| `storage` | 읽은 강의 목록을 브라우저에 저장 |
| `ecampus.kangnam.ac.kr` | 강의 페이지에서만 동작 |

## 현재 한계

- 마지막으로 방문한 **과목 하나만** 저장합니다.
- 아직 방문한 강의가 없으면 **예시 데이터**를 보여 줍니다.
- 파일을 내려받아 보관하지 않고, LMS 링크를 모아 보여 줍니다.

## 실행

```bash
npm install
npm run build
```

Chrome의 `chrome://extensions`에서 개발자 모드를 켜고 "압축해제된 확장 프로그램을 로드합니다"로 `dist` 폴더를 선택합니다.

## 기술

React · TypeScript · Vite · CRXJS · Manifest V3
