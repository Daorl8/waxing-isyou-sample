# STRUCTURE · waxing-isyou-sample (v0.1 · 원페이지 · Note Board)

```
waxing-isyou-sample/
├─ index.html                   단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                name = waxing-isyou-sample → waxing-isyou-sample.lgt3232.workers.dev
├─ .assetsignore                img/ · _old/ · 문서 · _deploy 배포 제외
├─ wi-garamond-v01.woff2        영문 세리프(EB Garamond 400–600 · 라틴만)
├─ wi-garamond-italic-v01.woff2 영문 이탤릭
├─ wi-pen-v01.woff2             손글씨(나눔펜 · 페이지 글자만)
├─ wi-pretendard-v01.woff2      본문 · 한글(Pretendard 300–700)
├─ wi-hero.webp                 상담 공간(#47 · 4:5)
├─ wi-wax.webp · wi-pack.webp   왁스 · 팩(#7 · #12 · 1:1)
├─ wi-bed.webp · wi-desk.webp   시술실(#46 · #6 · 4:5)
├─ wi-door.webp                 입구(#51 위쪽 · 2:1)
├─ og-wi.jpg · favicon.png
├─ img/                         원본 87장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(집게 메모 + 테이프 사진) → `#care` → `#menu`(띠 · 가격 메모 + 범위 3) → `#notes`(메모 2장 + 시술실 사진 2) → `#visit`(띠 · 입구 · 지도 · 정보) → 마지막 문의 메모 → 푸터 + `.quick`(톡톡 문의 · 문자 · 길찾기).

## 규칙
- 색: 종이 #F2ECE6 · 크라프트 #E5D8CA · 흰 메모 · 먹 #3A3330 · 보조 #665D57 · 선 #DDD2C8 · 브라운 #6E5446(메인 버튼 · 집게) · 테이프 #B8CAD3(장식만).
- 메모: `.note`(흰 카드 · 그림자) · `.note.clip`(::before · ::after 집게) · `.tape`(::before · ::after 테이프 · 사진 액자) · 히어로는 `overflow:hidden`(기울인 액자 · 테이프 가로 넘침 방지).
- `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 시간 nw(R-74) · 「네이버 플레이스」(R-77 · R-79) · 모서리 2px.
- 나타나기: 902디자인 방식 · 리빌 안 absolute는 `.note.clip` 집게 · `.tape` 테이프 · 목록 표시(부모가 relative라 기준 그대로).

## 링크
- 톡톡 talk.naver.com/profile/c/isyou(메인) · 문자 sms:01059375625 · 전화 010-5937-5625 · 네이버 플레이스 2072608837 · 블로그 isyou5937 · 인스타 @waxing_isyou
