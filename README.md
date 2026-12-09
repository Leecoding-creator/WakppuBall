# 왁뿌볼 청사과

빌드 과정 없는 정적 사이트입니다. `index.html` 하나로 동작합니다.

## Vercel 배포

### 방법 1. CLI
```bash
npm i -g vercel
cd wakppubol-vercel
vercel          # 처음엔 로그인 + 프로젝트 설정 질문 (전부 기본값 Enter)
vercel --prod   # 운영 배포
```

### 방법 2. GitHub 연동
1. 이 폴더를 GitHub 저장소로 push
2. vercel.com → Add New → Project → 저장소 Import
3. Framework Preset: **Other**, Build Command / Output Directory 비워두기 → Deploy

이후 push할 때마다 자동 배포됩니다.

## 참고
- 아이폰은 무음 모드면 Web Audio 소리가 나지 않습니다.
- Safari 공유 → "홈 화면에 추가" 하면 앱처럼 전체화면으로 열립니다.
