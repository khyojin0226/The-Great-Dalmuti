# 궁정 달무티 GitHub Pages 업로드용

이 폴더는 GitHub Pages에 그대로 올릴 수 있는 정적 버전입니다.

## 업로드할 파일

- `index.html`
- `assets/court-background.png`
- `assets/card-back.png`
- `assets/rank-emblems.png`
- `assets/rank-portraits.png`

GitHub 저장소의 루트에 위 파일/폴더를 올린 뒤 Settings > Pages에서 배포하면 링크로 접속할 수 있습니다.

## 중요한 제한

GitHub Pages는 정적 파일 호스팅만 지원합니다. 그래서 `server.js`처럼 방 상태와 WebSocket을 관리하는 서버 코드는 실행할 수 없습니다.

이 Pages 버전에서 가능한 것:

- 혼자서 AI와 플레이
- 같은 화면을 보며 돌아가며 플레이
- 친구에게 링크를 공유해서 각자 브라우저에서 체험

이 Pages 버전에서 불가능한 것:

- 친구들이 같은 방에 접속해 실시간 온라인 멀티플레이

실시간 온라인 멀티플레이까지 하려면 GitHub Pages 외에 Render, Railway, Fly.io, Supabase Realtime, Firebase, PartyKit 같은 별도 서버/실시간 백엔드가 필요합니다.
