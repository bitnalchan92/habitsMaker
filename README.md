# Habits Maker

토스 앱인토스(App in Toss) 플랫폼에서 실행되는 습관 트래커 앱 개발 프로젝트입니다.

> **현재 상태**: Weekly Todo React 예제를 기반으로 Habit 트래커로 전환 작업 진행 중

## 🚀 빠른 시작

```bash
# 의존성 설치
pnpm install

# 개발 서버 실행
pnpm dev
```

개발 서버: http://localhost:3000/

## 📋 프로젝트 상태

자세한 진행 상황 및 다음 단계는 [PROJECT_STATUS.md](./PROJECT_STATUS.md)를 참고하세요.

## 🏗️ 기술 스택

- **React 18.3.1** + TypeScript
- **@apps-in-toss/web-framework** - 토스 앱 통합 SDK
- **Rsbuild** - 빌드 도구
- **pnpm** - 패키지 매니저

## 📁 프로젝트 구조

```
~/github/habitsMaker/
├── _references/          # 앱인토스 예제 참고 자료
├── src/                  # 소스 코드
│   ├── App.tsx
│   ├── hooks/
│   └── components/
├── package.json
├── README.md
└── PROJECT_STATUS.md     # 상세 프로젝트 현황
```

## 📚 참고 자료

- `_references/` - 앱인토스 예제 참고 자료
- [앱인토스 개발자센터](https://developers-apps-in-toss.toss.im/)
- [GitHub 예제](https://github.com/toss/apps-in-toss-examples)

## 🛠️ 개발 명령어

```bash
# 개발 서버 실행
pnpm dev

# 프로덕션 빌드
pnpm build

# 빌드 프리뷰
pnpm preview

# 린트 검사
pnpm lint

# 앱인토스 배포 (콘솔 등록 후)
pnpm deploy
```
