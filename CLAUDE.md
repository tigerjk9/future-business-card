# CLAUDE.md — 미래 명함 메이커

## 한 줄 정의
입력(이름·MBTI·관심사·강점) + 사진(선택) → AI가 만든 2036년 가상 명함 + 자서전 → PNG 다운로드.

## 라이브 / 저장소
- 🌐 https://future-business-card.vercel.app/
- 🐙 https://github.com/tigerjk9/future-business-card

## 기술 스택
- 단일 `index.html` (Vanilla JS)
- Tailwind CSS CDN + Pretendard + html2canvas 1.4.1
- three.js 0.169.0 (import map, 결과 화면이 처음 나올 때 동적 로드) — 3D 명함 미리보기
- Gemini 3.5 Flash-Lite Text (`gemini-3.5-flash-lite`, JSON 모드)

## 핵심 데이터 구조
- `MBTI_QUESTIONS[]`: 10문항 (E/I × 3, S/N × 3, T/F × 2, J/P × 2) + 각 선택지의 axis value
- `MBTI_DATA{}`: 16유형 별명 + 한국어 강점 (40~50자)
- 명함 데이터: `{ name, company, title, slogan, email, website, bioTitle, bio, mbti }` (AI JSON 응답)
- `profilePhoto`: dataURL (선택, 4MB 이하)

## 핵심 결정
- **MBTI 10문항 빠른 테스트** (모달, 1분) — 결과 적용 시 MBTI 칩 자동 선택 + 강점 자동 입력 (수정 가능)
- **3D 플립 카드** — 클릭 시 0.9s rotateY(180deg), 앞면=명함 / 뒷면=자서전
- **프로필 사진 업로드** (선택) — 좌측 사이드바 90px 원형 아바타
- **아바타 우선순위**: 사진 → AI 추천 직업 이모지(`data.emoji`) → 이름 첫 글자 (Gemini JSON에 emoji 필드, 추가 비용 0)
- **Gemini Text JSON 모드** — 한 번 호출로 15개 필드 생성:
  `company, department, title, slogan, tagline(영문), skills[3], award, address, email, website, bioTitle, bio, mbti, emoji, name`
- **명함 정보 밀도** — 빈 공간을 무의미한 장식이 아닌 정보적 가치로 채움 (부서/팀, 핵심 역량 칩 3개, 영문 태그라인, 가상 수상, 가상 주소)

## 신분 옵션
- 초등학생 / 중학생 / 고등학생 / 대학생 / 직장인 / 기타 (초등학생 맨 앞)

## 자주 마주치는 이슈
- **이름 글자 fake bold:** `font-weight: 900`이 캡처 시점에 fallback fake bold로 흐릿해짐 → **800 사용** + `document.fonts.load("800 36px Pretendard", "한글샘플")` 트리거 + onclone에서 `#bc-name` 강제 스타일
- **세로 회전 텍스트 잘림:** `transform: rotate(-90deg)` 텍스트가 카드 밖으로 → 가로 배지로 교체 (`.bc-tag`)
- **그라디언트 텍스트 색 섞임:** html2canvas는 `-webkit-background-clip:text` 미지원 → onclone에서 단색 치환
- **뒷면 캡처 시 거울상:** PNG 다운로드 직전 항상 앞면으로 토글 후 캡처
- **html2canvas 글자 처짐:** baseline을 실제보다 아래로 잡아 배지·태그·밑줄·이모지가 어긋남 → `fixCardClone(doc)`이 캡처용 복제본에서만 글자를 위로 올림(PNG `onclone`과 3D 텍스처 공용, 배율 `H2C_TEXT_SHIFT` 1.75는 크롬 실측)
- **3D 명함:** 텍스처는 `#biz-preview`·`#biz-back`을 html2canvas로 그린 것(내용 바뀌면 `card:rendered`로 다시 그림). 3D가 켜지면 DOM 명함은 `clip`으로 숨기되 크기는 유지 — PNG 저장은 계속 DOM에서

## 변경 핵심 이력
- 2026-12-07: 예외 처리 — `normalizeCard`로 응답 검증(핵심 company·title·slogan·bio 없으면 실패, 부가 항목은 숨김), `callGeminiText` 한국어 오류·45초 제한·코드펜스 제거·`x-goog-api-key` 헤더, 결과 화면 근처 `#result-msg` 안내, PNG 저장 try/finally, 사진 형식 검사
- 2026-11-19: three.js 3D 명함(뒤집기·좌우 밀기·기울여 보기) + html2canvas 글자 처짐 보정
- 2026-04-19: 초기 출시 → MBTI 10문항 + 강점 자동 입력 → 3D 플립 카드 → 프로필 사진 업로드 + 사이드바 확장 → 이름 fake bold 수정

## 관련 문서
- [PRD.md](./PRD.md)
