# frontend

React + 카카오맵 API 기반 혼잡도 시각화 UI입니다.

## 설치 및 실행

```bash
npm install
cp .env.example .env   # 환경변수 입력
npm run dev
```

## Vercel 배포

```bash
npm run build
vercel --prod
```

## 환경변수

| 변수명 | 설명 |
|---|---|
| `VITE_API_BASE_URL` | 백엔드 API 주소 (예: http://localhost:8000) |
| `VITE_KAKAO_MAP_APP_KEY` | 카카오 JavaScript 앱키 (없으면 지도 대신 안내 문구 표시) |
