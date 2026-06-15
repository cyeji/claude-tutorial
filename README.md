
## 클로드코드 공식 플러그인 4개로 토큰 절약 끝

1. session-report
 - 어디서 새는지 측정
 - ❯ /session-report:session-report --since 24h
2. claude-md-management
 - 매 요청 세금 깎기
 - /claude-md-management:revise-claude-md
   - 명령이 끝나고 작업이 끝나기 전 실행해주는 명령어 
     - 대화패턴 , 작업패턴 , 함정을 추출해서 claude.md에 추가할 내용을 보여줌
     - 회의끝나고 작성해주는 회의록 느낌
 - /claude-md-management:claude-md-improver
   - 주기적 - 분기별 감시관
   - 
3. serena
 - 코드 검색 의미 기반으로
   - grep으로 검색하는 방식이 아닌 LSP 의미 기반 검색으로 진행됨
   - 
4. hookify
 - 재시도 사이클 차단 (하네스 엔지니어링 핵심 도구)
<img width="508" height="371" alt="image" src="https://github.com/user-attachments/assets/4fed381b-49e7-470a-9bbd-e6407652b6f0" />

## 클로드코드로 카드뉴스 만들기
1. 왜 AI 이미지 생성 대신 HTML/CSS로 카드 뉴스를 만드는가 (정밀 제어 · 템플릿화 · 무료)
2. 컨텍스트 수집 → 플랜 모드 → 구현 3단계 워크플로우 적용
3. 커버 + 본문 + CTA 총 8장 카드 HTML 자동 생성
4. Playwright CLI로 HTML을 1080×1350 PNG로 캡처
5. skill-creator 플러그인으로 영구 재사용 가능한 스킬 만들기
6. 에피소드 디렉터리 구조로 프로젝트 리팩토링
