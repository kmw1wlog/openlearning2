# 오픈러닝랩

작은 교육·복지 현장을 위한 AI 활용 온보딩 커뮤니티 MVP입니다.

오픈러닝랩은 직접 AI 모델을 만들거나 외부 AI API를 호출하지 않습니다. 대신 작은 현장 실무자가 이미 쓰고 있는 Gemini, ChatGPT, Claude, Canva, NotebookLM, Google Forms/Sheets, Gamma 같은 도구를 업무에 더 쉽게 적용하도록 돕습니다.

핵심 흐름:

로드맵 → 템플릿 → 프롬프트 복사 → 외부 AI 사용 → 결과 저장 → 성과 측정 → 안전 점검 → 커뮤니티 공유 → 재사용

## 주요 기능

- 랜딩 페이지에서 제품 목적과 안전 원칙 소개
- 온보딩 진단 후 역할·업무 기준 추천 로드맵 제공
- 오늘의 AI 현장 미션 중심 대시보드
- 5개 로드맵, 24개 미션, 32개 템플릿 seed 데이터
- 템플릿 상세의 프롬프트 빌더와 복사 기능
- 외부 AI 결과물을 localStorage 기반 산출물로 저장
- 기존 시간 / AI 활용 후 시간 / 적용 대상 수 기록
- 성과 대시보드에서 절감 시간, 공유 수, 재사용 수 확인
- 개인정보 체크리스트를 통과한 산출물만 커뮤니티 공유
- 커뮤니티 사례를 내 작업실로 복사해 재사용
- 에이전트/자동화 요청 등록, 투표, 상태 표시
- JSON 내보내기 / 가져오기 / 데모 데이터 초기화

## 기술 스택

- Next.js 15
- TypeScript
- App Router
- React
- Tailwind CSS
- localStorage persistence
- lucide-react

## 실행 방법

```bash
npm install
npm run dev
```

검증 명령:

```bash
npm run typecheck
npm run lint
npm run build
```

## 라우트 목록

- `/` 랜딩 페이지
- `/onboarding` 온보딩 진단
- `/dashboard` 홈 대시보드
- `/roadmaps` 로드맵 목록
- `/roadmaps/[roadmapId]` 로드맵 상세
- `/missions/[missionId]` 미션 상세
- `/templates` 템플릿 도서관
- `/templates/[templateId]` 템플릿 상세 + 프롬프트 빌더 + 산출물 저장
- `/workspace` 내 작업실
- `/workspace/[artifactId]` 산출물 상세 + 공유
- `/impact` 성과 대시보드
- `/community` 사례 공유 / 인기 템플릿 / 에이전트 요청
- `/safety` 개인정보·윤리 가이드

## localStorage 기반 MVP인 이유

이번 구현은 지원사업 제출용·시연용 MVP를 목표로 했습니다. 그래서 실제 로그인, 서버 DB, 결제, 외부 추적 도구 없이도 아래 경험이 한 번에 보이도록 설계했습니다.

- 온보딩
- 템플릿 사용
- 산출물 저장
- 성과 확인
- 안전 점검 후 공유
- 사례 재사용

데이터는 `open-learning-lab-state-v1` 키로 저장되며, 추후 DB/Auth/API로 바꾸기 쉽도록 타입, seed, 저장소 유틸, Context reducer 구조를 분리했습니다.

## 실제 AI API를 호출하지 않는 이유

- 이 MVP의 본질은 “AI 생성기”가 아니라 “현장 업무 적용 앱”이기 때문입니다.
- 사용자는 프롬프트를 복사해 기존 외부 AI 도구에서 결과물을 만들고, 앱에는 성과와 노하우를 저장합니다.
- 시연 단계에서 개인정보와 운영 복잡도를 줄이기 위해 서버 연동을 의도적으로 제외했습니다.

## 개인정보 안전 원칙

- 실제 학생 이름 입력 금지
- 보호자 연락처 입력 금지
- 상담 내용, 진단명, 가정환경 등 민감정보 입력 금지
- 실제 사례는 비식별화 후 사용
- AI 결과물은 반드시 사람이 최종 검토
- 공유 전 개인정보 체크리스트 통과 필요
- 자동 위험 키워드 탐지는 보조 장치이며 완전하지 않음

## 향후 확장 방향

- Auth
- DB persistence
- 기관별 워크스페이스
- 실제 커뮤니티 서버
- AI 도구 API 연동
- 에이전트 레시피 빌더

## 문서

- 구현 보고서: [docs/CODEX_IMPLEMENTATION_REPORT.md](docs/CODEX_IMPLEMENTATION_REPORT.md)
