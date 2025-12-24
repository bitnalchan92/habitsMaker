# 다음 작업 단계

이 파일은 Habit 트래커 개발을 위한 단계별 작업 가이드입니다.

## Phase 1: 기본 Habit 트래커 기능 구현

### 1단계: 데이터 모델 변경 ⏳
- [ ] `TaskItemType` → `HabitItemType` 으로 변경
  - 파일: `src/hooks/useTaskState.ts`
  - 추가 필드:
    - `streak: number` - 연속 달성 일수
    - `category?: string` - 카테고리 (운동, 공부, 건강 등)
    - `checkHistory: Record<string, boolean>` - 날짜별 체크 히스토리

### 2단계: Hook 리팩토링
- [ ] `useTaskState.ts` → `useHabitState.ts` 로 리네임
- [ ] 연속 기록 계산 로직 추가
  - 매일 체크시 streak 증가
  - 하루 놓치면 streak 초기화
- [ ] 히스토리 관리 로직 추가

### 3단계: UI 컴포넌트 수정
- [ ] `TaskItem.tsx` → `HabitItem.tsx`
  - 체크박스로 완료 표시
  - Streak 카운터 표시
  - 카테고리 뱃지 추가
- [ ] `TaskList.tsx` → `HabitList.tsx`
  - ToDo/Done 구분 제거
  - 단일 습관 리스트로 변경

### 4단계: 메인 App 수정
- [ ] `App.tsx` 구조 변경
  - ToDo/Done 이중 리스트 → 단일 Habit 리스트
  - 날짜별 체크 상태 표시
  - 주간 달성률 표시

## Phase 2: 통계 및 시각화

### 5단계: 통계 컴포넌트
- [ ] `Statistics.tsx` 생성
  - 주간 달성률
  - 월간 달성률
  - 가장 긴 연속 기록
- [ ] 간단한 차트 라이브러리 추가 고려

### 6단계: 달력 뷰
- [ ] `CalendarView.tsx` 생성
  - 월간 캘린더에 체크 표시
  - GitHub contribution 스타일

## Phase 3: 추가 기능

### 7단계: 카테고리 관리
- [ ] 카테고리 추가/편집/삭제
- [ ] 카테고리별 필터링
- [ ] 색상 테마

### 8단계: 알림 기능 (선택)
- [ ] 토스 앱 알림 API 활용
- [ ] 시간대별 리마인더

## 권장 작업 순서

처음 시작할 때:
```bash
# 1. 개발 서버 실행
pnpm dev

# 2. 새 브랜치 생성 (선택)
git init
git checkout -b feature/habit-tracker

# 3. Phase 1 - 1단계부터 시작
# src/hooks/useTaskState.ts 파일 수정
```

## 참고할 예제 파일들

- `_references/weekly-todo-react/` - 현재 베이스 코드
- `_references/with-storage/` - Storage API 사용법
- `_references/with-haptic-feedback/` - 체크시 햅틱 피드백
- `_references/with-share-text/` - 습관 달성 공유 기능

## 개발 팁

1. **점진적 개발**: 한 번에 모든 것을 바꾸지 말고 단계별로 진행
2. **자주 테스트**: 각 단계마다 브라우저에서 확인
3. **데이터 유지**: Storage API로 데이터가 잘 저장되는지 확인
4. **타입 안정성**: TypeScript 타입을 먼저 정의하고 구현

## Claude에게 요청할 수 있는 것들

- "Phase 1 - 1단계 작업을 시작해줘"
- "HabitItemType 인터페이스를 정의해줘"
- "연속 기록 계산 로직을 구현해줘"
- "통계 화면을 만들어줘"

나중에 Claude를 실행하면 이 파일들을 참고해서 바로 작업을 이어갈 수 있습니다!
