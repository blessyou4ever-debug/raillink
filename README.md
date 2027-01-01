# RailLink PWA + 프록시

공공데이터포털 API 키를 프론트엔드에서 제거하고 Cloudflare Workers 프록시 비밀값으로 옮긴 버전.

## 구성

- `index.html` — RailLink 본체 (키 없음, 프록시만 호출)
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`, `sw.js` — PWA 패키지
- `worker.js` — Cloudflare Workers 프록시 (GitHub 레포에는 올리지 않아도 됨)

## 배포 순서

1. Cloudflare 대시보드 → Workers & Pages → Create → Worker 생성 (이름 예: `raillink-proxy`)
2. `worker.js` 내용을 붙여넣고 Deploy
3. Worker 설정 → Variables and Secrets → 비밀값 `DATA_GO_KR_KEY`에 공공데이터포털 인증키 등록
4. Worker 주소(`https://raillink-proxy.<계정>.workers.dev`)를 꼼꼼이에게 알려주면 `index.html`의 `PROXY_BASE`를 교체해 GitHub 레포에 올림
5. GitHub 공개 레포 `raillink` 생성 후 Pages 활성화 (main, /(root))
6. 폰에서 `https://blessyou4ever-debug.github.io/raillink/` 열어 조회 확인 후 앱 설치
7. 확인 끝나면 EdgeOne 배포 내리기

## 프록시 제한

- 허용 조회 3개만: 도시 목록, 도시별 역 목록, 열차 정보
- 허용 출처: `https://blessyou4ever-debug.github.io`만
- 역 목록 7일, 열차 정보 30분 캐시로 호출량 절감
- 키 문제(한도 소진 등)가 생기면 공공데이터포털에서 재발급 후 비밀값만 교체
