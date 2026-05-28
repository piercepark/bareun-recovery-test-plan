# 회복 vs 운동 비율 테스트

패시브 스트레칭 & 필라테스 홈페이지용 진단 테스트.
유저의 신체 상태를 10문항으로 분석해 "회복" vs "활력" 필요 비율(%)을 시각화하고 1:1 카톡 상담으로 연결한다.

## 파일

| 파일 | 용도 |
|---|---|
| [기획안_v2.md](./기획안_v2.md) | 개발자 복사용 최종 기획안 (질문·알고리즘·UI·트래킹 전체 명세) |
| [test.html](./test.html) | **동작하는 테스트 데모** — 인트로→질문 10→정보입력→결과 전체 흐름 |
| [result-page-mockup.html](./result-page-mockup.html) | 3개 케이스 결과 페이지 비교 시안 (디자인 검수용) |

## 라이브 미리보기 (GitHub Pages)

- 동작 데모: https://piercepark.github.io/bareun-recovery-test-plan/test.html
- 결과 시안 (3 케이스 비교): https://piercepark.github.io/bareun-recovery-test-plan/result-page-mockup.html

## 데모와 운영의 차이

`test.html`은 프론트엔드만 구현된 데모입니다. 실제 운영 시 추가 필요:
- 카카오톡 채널 URL 연결 (현재는 alert)
- 노션 DB 저장 (현재는 localStorage)
- GA4 트래킹 (현재는 console.log)
- 카카오 공유 SDK (현재는 alert)

## 개발 시작 전 운영자에게 확인 필요

`기획안_v2.md` §14에 정리:
- 카카오톡 채널 URL
- 노션 DB + 통합 토큰
- 호스팅 환경
- GA4 측정 ID
- 약관 페이지 URL
- 카카오 공유 SDK 앱 키
- 도메인
