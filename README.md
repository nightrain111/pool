# 북일 포켓볼 동아리

15구 포켓볼 미니 게임 + 멤버 승률 기록기 (중훈 · 지훈 · 승우 · 서우)

- 기록 입력·조회: 누구나
- 기록 삭제: 관리자만
- 저장소: Firebase Firestore, 호스팅: GitHub Pages

## 배포 순서

### 1. Firebase
1. https://console.firebase.google.com 에서 프로젝트 만들기
2. **Firestore Database** 만들기 (위치: `asia-northeast3` 서울)
3. **Authentication** → 로그인 방법 → **Google** 사용 설정
4. 프로젝트 설정 → 내 앱 → 웹 앱 추가 → `firebaseConfig` 값 복사
5. `index.html` 상단의 `firebaseConfig`에 붙여넣기

### 2. GitHub Pages
1. GitHub에서 새 저장소 `bugil-pool` 만들기 (Public)
2. `index.html`, `firestore.rules`, `README.md` 업로드
3. Settings → Pages → Branch: `main` / `(root)` → Save
4. 주소: `https://<아이디>.github.io/bugil-pool/`
5. Firebase → Authentication → 설정 → 승인된 도메인에 `<아이디>.github.io` 추가

### 3. 관리자 설정
1. 배포된 사이트 맨 아래 **관리자 로그인** → 표시되는 UID 복사
2. `index.html`의 `ADMIN_UID`, `firestore.rules`의 `PASTE_ADMIN_UID`에 붙여넣기
3. Firestore → 규칙 탭에 `firestore.rules` 내용 붙여넣고 **게시**
4. `index.html` 다시 커밋
