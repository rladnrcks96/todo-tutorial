# Todo Tutorial

[Claude Code Playbook](https://docs.claude-hunt.com) 강의의 실습용 저장소입니다. Next.js 와 shadcn/ui 로 시작하는 작은 Todo 앱을 단계별로 발전시키며 Claude Code 사용법을 익힙니다.

이 저장소는 완성된 앱이 아니라, 챕터가 진행될수록 기능이 하나씩 추가되는 **학습용 예제**입니다. 할 일을 추가·검색·필터링·정렬하는 기본적인 Todo 앱을 뼈대로 삼아, 각 챕터에서 Claude Code로 기능을 확장하거나 리팩터링하는 과정을 실습합니다.

### 주요 기능

- 할 일 추가 / 완료 처리 (`todo-input`, `todo-item`)
- 키워드 검색 (`todo-search`)
- 카테고리별 필터링 (`todo-category-filter`)
- 완료 여부 필터링 (`todo-filter`)
- 정렬 (`todo-sort`)
- 라이트 / 다크 테마 전환 (`theme-provider`)

### 프로젝트 구조

```
app/                # Next.js App Router 엔트리 (layout, page, 전역 스타일)
components/         # Todo 관련 컴포넌트와 테스트 파일
components/ui/      # shadcn/ui 로 생성된 UI 프리미티브
hooks/              # 커스텀 React 훅
lib/                # 유틸리티 함수
```

## 관련 링크

- 강의 본문: https://docs.claude-hunt.com
- 수강생 결과물 공유: https://claude-hunt.com

## 기술 스택

- Next.js 16 (App Router, Turbopack)
- React 19
- Tailwind CSS v4
- shadcn/ui (radix-maia 스타일, taupe 베이스)
- TypeScript / ESLint / Prettier
- 패키지 매니저: bun 1.3.6

## 시작하기

### 사전 준비물

- [bun](https://bun.sh) 1.3.6 이상 (`curl -fsSL https://bun.sh/install | bash` 로 설치)
- Node.js 런타임 (Next.js 16 실행을 위해 필요)

### 설치 및 실행

1. 저장소를 클론합니다.

   ```bash
   git clone <이 저장소의 URL>
   cd todo-tutorial
   ```

2. 의존성을 설치합니다.

   ```bash
   bun install
   ```

3. 개발 서버를 실행합니다.

   ```bash
   bun dev
   ```

4. 브라우저에서 [http://localhost:3000](http://localhost:3000) 을 열어 앱을 확인합니다. 코드를 수정하면 Turbopack 이 자동으로 변경사항을 반영합니다.

자주 쓰는 스크립트:

```bash
bun dev            # 개발 서버 실행
bun run build      # 프로덕션 빌드
bun run start      # 빌드 결과 실행
bun run lint       # ESLint
bun run typecheck  # tsc --noEmit
bun run format     # Prettier 포맷팅
bun run test       # Vitest 테스트 실행
bun run test:watch # Vitest watch 모드
```

## 챕터별 시작 브랜치

각 레슨은 시작 시점의 코드 상태를 브랜치로 제공합니다. 레슨 본문에서 안내하는 브랜치로 전환한 뒤 따라가시면 됩니다.

```shell
git checkout ch02-03
```

## 컴포넌트 추가

shadcn/ui 컴포넌트는 다음과 같이 추가합니다.

```bash
bunx --bun shadcn@latest add button
```

`components/ui` 디렉토리에 컴포넌트가 추가됩니다.

## 컴포넌트 사용

```tsx
import { Button } from "@/components/ui/button";
```

## Contributors

- 토이크레인 - Frontend Developer
