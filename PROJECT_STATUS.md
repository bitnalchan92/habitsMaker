# Habits Maker 프로젝트 현황

## 프로젝트 개요
토스 앱인토스(App in Toss) 플랫폼에서 실행되는 Habit 트래커 앱 개발 프로젝트

## 현재 상태 (2024-12-24)

### 완료된 작업
- ✅ 프로젝트 디렉토리 생성 (`~/github/habitsMaker`)
- ✅ 앱인토스 예제 다운로드 및 참고 자료 정리 (`_references/` 디렉토리)
- ✅ React 기반 Weekly Todo 예제를 프로젝트 베이스로 설정
- ✅ pnpm으로 의존성 설치 완료
- ✅ 개발 서버 실행 확인 (http://localhost:3000)

### 프로젝트 구조
```
~/github/habitsMaker/
├── _references/          # 앱인토스 예제 참고 자료
│   ├── weekly-todo-react/
│   ├── weekly-todo-vue/
│   ├── with-storage/
│   └── ... (기타 예제들)
├── src/                  # 현재 프로젝트 소스 (weekly-todo-react 기반)
│   ├── App.tsx           # 메인 앱 컴포넌트
│   ├── hooks/
│   │   └── useTaskState.ts  # 태스크 상태 관리 (Storage API 사용)
│   └── components/
│       ├── Week.tsx
│       ├── TaskList.tsx
│       ├── TaskItem.tsx
│       └── ...
├── package.json
└── tsconfig.json
```

### 기술 스택
- **프레임워크**: React 18.3.1 + TypeScript
- **빌드 도구**: Rsbuild (Granite 사용)
- **패키지 매니저**: pnpm
- **주요 라이브러리**:
  - `@apps-in-toss/web-framework` - 토스 앱 통합 SDK
  - `date-fns` - 날짜 처리
  - `sortablejs` - 드래그 앤 드롭
  - `remixicon` - 아이콘

## 현재 앱 기능 (Weekly Todo 예제)
- 주간 단위 날짜 선택
- ToDo/Done 리스트 관리
- 태스크 추가/삭제
- 좋아요(중요) 표시
- 로컬 스토리지에 데이터 저장
- 드래그 앤 드롭으로 정렬

## 다음 단계: Habit 트래커로 전환

### 계획된 기능
1. **습관 목록 관리** - 습관 추가/삭제/수정
2. **일일 체크** - 매일 습관 완료 여부 체크
3. **연속 기록 (Streak)** - 연속 달성 일수 표시
4. **주간/월간 통계** - 달성률 시각화
5. **카테고리 분류** - 건강, 공부, 운동 등
6. **알림 기능** (선택) - 리마인더

### 작업 가이드
1. `src/App.tsx` - ToDo → Habit 개념으로 변경
2. `src/hooks/useTaskState.ts` → `useHabitState.ts` 로 변경
   - 연속 기록 계산 로직 추가
   - 습관별 체크 히스토리 저장
3. 새 컴포넌트 생성
   - `HabitItem.tsx` - 습관 카드 (체크박스 + 연속 기록)
   - `StreakCounter.tsx` - 연속 달성 표시
   - `Statistics.tsx` - 통계 화면

## 실행 방법

### 개발 서버 시작
```bash
cd ~/github/habitsMaker
pnpm dev
```
- 로컬: http://localhost:3000/

### 빌드
```bash
pnpm build
```

### 배포 (앱인토스 콘솔 등록 후)
```bash
pnpm deploy
```

## 참고 자료

### 공식 문서
- [앱인토스 개발자센터](https://developers-apps-in-toss.toss.im/)
- [앱인토스 메인](https://toss.im/apps-in-toss)
- [GitHub 예제](https://github.com/toss/apps-in-toss-examples)

### 로컬 참고 파일
- `_references/weekly-todo-react/` - 현재 베이스 예제
- `_references/with-storage/` - Storage API 사용법
- `_references/with-haptic-feedback/` - 햅틱 피드백 (체크시 활용 가능)
- `_references/with-share-text/` - 공유 기능

## 현재 실행 중인 서버
- Background process ID: 확인 필요 (`ps aux | grep granite`)
- 포트: 3000, 8081

서버 종료 필요시:
```bash
pkill -f "granite dev"
```

## 메모
- 프로젝트명은 아직 미정 (현재 working name: habitsMaker)
- 토스 앱인토스 콘솔 등록 필요
- 3,000만 토스 유저에게 앱 설치 없이 제공 가능
