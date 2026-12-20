# 제주 스튜디오 위 (STUDIO WE JEJU) 모바일 소개 페이지

제주시 노형동 돌담·숲 뷰 프라이빗 파티룸 **스튜디오 위**의 모바일 우선 소개 사이트입니다.
인스타그램 프로필(`@studio_we_jeju`), 네이버 플레이스 '홈페이지' 링크용으로 쓰며, GitHub Pages에 그대로 올려 배포합니다.

- 구성 파일: `index.html` (HTML · CSS · JS 모두 한 파일), `assets/` (사진 15장 + 서브셋 웹폰트 4개, 약 2.6MB)
- 외부 의존성 없음: 폰트·이미지 모두 `assets/`에서 로컬로 불러옵니다. (GitHub Pages에서 바로 동작)

## 섹션 구성 (위 → 아래)

1. 히어로 — "제주 브라이덜샤워, 돌담과 숲이 들어오는 통유리 뷰에서" + '1. 네이버 예약하기' / '2. 카카오 채널로 보증금 반환 계좌 남기기' 버튼
2. 빠른 정보 (주소 · 영업시간 · 3시간 타임 · 주차)
3. 베스트 리뷰 하이라이트 바 — 4.91 · 방문자 리뷰 293건, 실제 후기 한 줄 인용, `#reviews`로 이동
4. GALLERY (`#gallery`) — 사진 12장 (누르면 크게 보기), 인스타그램 링크
5. SIGNATURE (`#package`, 앵커 별칭 `#signature`) — 브라이덜샤워 / 프로포즈 / 돌담 뷰 백일상 3개 카드
6. ABOUT (`#space`, 앵커 별칭 `#about`) — 공간 소개 및 특징 6가지
7. PRICE — 네이버 예약 기준 요금표 (180,000원 · 250,000원 · 300,000원)
8. EVENT — 카카오채널 추가 + 네이버 '인물사진' 리뷰 + 인스타그램 팔로우 혜택
9. REVIEWS — 별점 4.91 · 방문자 리뷰 293 · 블로그 리뷰 19, 실제 리뷰 발췌 5개
10. BOOKING — 예약 방법 4단계 (네이버 예약 → 입금 → 카톡 전달 → 확정)
11. NOTICE — 예약 전 확인사항(FAQ 아코디언)
12. LOCATION — 주소 · 지도 버튼(네이버 지도 / 카카오맵 / 전화) · 예약·문의 링크
13. FOOTER + 모바일 하단 고정 바(전화 · 1. 네이버 예약하기 · 2. 카카오 채널로 보증금 반환 계좌 남기기)

## 자주 바꾸는 곳

| 바꾸고 싶은 것 | 수정 위치 (`index.html`) |
|---|---|
| 요금·상품 | `<section id="price">` 안 `<table class="price-table">` 행, `<section id="package">` 카드의 가격 |
| 이벤트 혜택 | `<section id="event">` 의 `event-list` 목록 |
| 리뷰 | `<section id="reviews">` 의 `<article class="rev">` 블록 (네이버 리뷰 발췌) |
| 예약 전 확인사항 | `<section id="rules">` 의 `<details>` 블록 |
| 계좌·예약 방법 | `<section id="booking">` 의 `.acct` 부분 |
| 주소·전화·링크 | `<section id="location">`, `<footer>`, `<nav class="dock">` |

- **네이버 예약**: https://m.booking.naver.com/booking/12/bizes/1329635
- **카카오톡 채널**: https://pf.kakao.com/_qlTRn
- **인스타그램**: https://www.instagram.com/studio_we_jeju
- **네이버 플레이스**: https://m.place.naver.com/place/1382657315

## 공개 페이지에 넣지 말 것

확정 고객에게만 카카오톡으로 안내하는 내용(와이파이 비밀번호, LP·블루투스 스피커 연결, 빔프로젝터 리모컨,
배달 도착 입구, 조명 사용 팁 등)은 이 공개 페이지에 넣지 않습니다. 그 내용은
`mini-apps/studio-wi/index.html` 의 **확정 고객 안내 (비공개)** 카드에만 있습니다.

## 배포

저장소 루트에 이 폴더의 내용(`index.html`, `assets/`)을 올리고 GitHub Pages를 켜면 됩니다.
(브리에 사이트와 별도 저장소 사용을 권장 — 예: `studio-we` 저장소)
