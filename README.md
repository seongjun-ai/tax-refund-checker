# 2026 연말정산 · 12월 마감 놓친 환급 체크기

모바일 퍼스트 단일 `index.html` 정적 웹앱. 빌드·서버·DB 없음.

- 대상 선택: 직장인 / 3.3% 프리랜서 / 병행 (대상별로 받을 수 없는 공제는 자동 비활성화)
- 체크리스트 7개: 연금저축·IRP, 고향사랑기부, 월세, 카드 25% 전략, 중소기업 취업자 감면, 노란우산공제, 경정청구
- 결과: 12/31 전 액션 리스트 + 결과 요약 복사 / 공유
- 하단 추천 배너 2개 (초대코드 원클릭 복사)
- 체크 상태는 브라우저 localStorage에만 저장

기준: 2026년 귀속(2027년 1~2월 정산) 공개 자료, 2026-12-03 확인.

## 배포

### GitHub Pages (Actions 워크플로 포함)
1. Settings → Pages → Source: **GitHub Actions**
2. `main`에 푸시하면 `.github/workflows/pages.yml`이 자동 배포
> 비공개(private) 레포는 무료 플랜에서 Pages가 안 됩니다 → 레포를 Public으로 하거나 Cloudflare Pages 사용

### Cloudflare Pages
1. Workers & Pages → Create → Pages → Connect to Git → 이 레포 선택
2. Framework preset: **None**, Build command: 비움, Build output directory: `/`
3. Save and Deploy

## 수정
- 항목·문구: `index.html`의 `ITEMS` 배열
- 배너 링크·초대코드: `index.html` 하단 `.banner` 블록
