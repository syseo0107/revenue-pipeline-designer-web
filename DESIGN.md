# DESIGN.md — 3중 수익 파이프라인 웹 디자인 시스템

> 이 프로젝트의 모든 페이지는 이 토큰을 따라 구축됩니다. AI 기본값을 적용하지 않습니다.

## Direction
**Swiss/International Typographic + Minimalism**
- 느낌: 시니어 전략기획가의 내부 메모체. 명확하고 단정하게. 복잡한 구조(Step별, 테이블, 흐름도)를 명확하게 표현.
- 색상: 프리미엄하지만 차갑지 않은 톤. 신뢰와 전문성.
- **무엇이 아닌가**: Gradient background ✗ | Bright neon ✗ | Cream + Terracotta ✗ | Card overflow ✗ | Emoji markers ✗ | 외로운 single accent ✗ | 가운데 정렬 최소화 ✗

## Palette

| 역할 | 토큰명 | HEX | RGB | 용도 |
|---|---|---|---|---|
| **Ground** | `ground-primary` | `#FFFFFF` | 255, 255, 255 | 메인 배경, 카드 배경 |
| **Ground** | `ground-secondary` | `#F9F8F7` | 249, 248, 247 | 섹션 배경, 대비 필요 시 |
| **Ground** | `ground-tertiary` | `#F3F1F0` | 243, 241, 240 | 테이블 얼터네이팅, 사이드바 |
| **Ink** | `ink-primary` | `#1A1816` | 26, 24, 22 | 본문, 헤딩, 최고 대비 |
| **Ink** | `ink-secondary` | `#5D5953` | 93, 89, 83 | 보조 텍스트, 라벨 |
| **Ink** | `ink-tertiary` | `#8B8580` | 139, 133, 128 | 힌트, placeholder, 비활성 |
| **Accent** | `accent-primary` | `#2E5A6E` | 46, 90, 110 | 주요 버튼, 링크, 강조 (깊은 슬레이트 블루) |
| **Accent** | `accent-light` | `#E8F0F5` | 232, 240, 245 | Accent 배경, 하이라이트 |
| **Semantic** | `critical` | `#C7452A` | 199, 69, 42 | 경고, 에러, 위험 |
| **Semantic** | `critical-light` | `#FDF3F0` | 253, 243, 240 | Critical 배경 |
| **Semantic** | `success` | `#4D7D6C` | 77, 125, 108 | 완료, 성공, 체크 |
| **Semantic** | `success-light` | `#F0F5F3` | 240, 245, 243 | Success 배경 |
| **Semantic** | `caution` | `#B8860B` | 184, 134, 11 | 주의, 진행중 |
| **Semantic** | `caution-light` | `#FBF5E6` | 251, 245, 230 | Caution 배경 |

**WHY**: 
- Accent는 신뢰(B와 슬레이트)를 담은 깊은 톤. 액세스 문제 없고, 프리미엄하지만 차갑지 않음.
- Ground는 거의 흰색이지만 미세한 뉘앙스(249, 248, 247)로 단정함을 살림.
- Semantic은 Accent와 명확히 분리해서 의도치 않은 혼동 방지.

## Type

| 역할 | 폰트명 | 용도 | 크기 | 행높이 | 자간 | 무게 |
|---|---|---|---|---|---|---|
| **Display** | `Pretendard` | 페이지 헤딩, 섹션 제목 | 48px / 32px | 1.2 | -0.01em | 700 (Bold) |
| **Heading** | `Pretendard` | 소제목, 테이블 헤더 | 24px / 20px | 1.3 | -0.005em | 600 (SemiBold) |
| **Body** | `Pretendard` | 본문, 설명, 테이블 셀 | 16px | 1.6 | 0 | 400 (Regular) |
| **Small** | `Pretendard` | 라벨, 도움말, 주석 | 14px | 1.5 | 0 | 400 (Regular) |
| **Mono** | `Fira Code` or `IBM Plex Mono` | 데이터, 근거 표시([D]/[A]/[B]) | 14px | 1.5 | 0 | 400 (Regular) |

**WHY**: 
- Pretendard: 한글·영문 모두 고급스럽고 명확. 가독성 최고.
- 행높이 1.6(본문)은 ~65자 폭에 최적. 테이블/데이터는 1.5로 타이트하게.
- 모노는 "[D]" 같은 근거 표시, 수식, 코드에만 사용해서 의미 강화.

## Spacing & Shape

| 토큰 | 값 | 용도 |
|---|---|---|
| `space-xs` | 4px | 아이콘-텍스트 간격, 타이트 셀 |
| `space-sm` | 8px | 버튼 패딩, 작은 갭 |
| `space-md` | 16px | 카드 패딩, 텍스트 블록 간격 |
| `space-lg` | 24px | 섹션 내부 여백, 모듈 간격 |
| `space-xl` | 32px | 섹션 사이 간격 |
| `space-2xl` | 48px | 페이지 톱 여백, 큰 여백 |
| `space-3xl` | 64px | 섹션 사이 호흡 |
| `radius-sm` | 4px | 작은 버튼, 입력박스 |
| `radius-md` | 8px | 카드, 일반 요소 |
| `radius-lg` | 12px | 큰 카드, 패널 |
| `border-thin` | 1px | 테이블 선, 가는 보더 |
| `border-regular` | 2px | 주요 테두리 |

**WHY**: 
- 기본 단위 8px. 가독성 위해 카드 모서리는 가볍게(4px 아님, 8px).
- 넉넉한 여백(`space-lg` 이상 섹션 간격)이 "단정함"의 핵심.
- Radius는 최소화(4px 선택 아님, 8px 표준). 미니멀함 유지.

## Components

### 버튼
- **Primary**: `background: accent-primary`, `color: white`, `padding: space-sm space-md`, `radius: radius-sm`, `font-weight: 600`
- **Secondary**: `background: ground-tertiary`, `color: ink-primary`, `padding: space-sm space-md`, `border: 1px accent-primary`, `radius: radius-sm`
- **Text**: `color: accent-primary`, `text-decoration: underline`, `border: none`, `background: transparent`
- **Hover**: 모든 버튼 `opacity: 0.9` or 1px 더 어두운 톤
- **Disabled**: `opacity: 0.5`, `cursor: not-allowed`

### 테이블
- 헤더: `background: ground-tertiary`, `font-weight: 600`, `color: ink-primary`, `border-bottom: border-regular accent-primary`
- 행: `border-bottom: border-thin ground-secondary`
- Hover 행: `background: accent-light`
- 셀 패딩: `space-sm` (세로), `space-md` (가로)
- 얼터네이팅 (옵션): 행 번호마다 `background: ground-secondary`

### 카드 / 박스
- 배경: `ground-primary` or `ground-secondary`
- 보더: `border: border-thin ground-secondary`
- 패딩: `space-md`
- Radius: `radius-md`
- 액센트 바 금지(no colored left border). 단, 중요 경고는 `border-left: 2px critical` 허용.

### 입력(Input)
- 배경: `ground-primary`
- 보더: `border: border-thin ink-tertiary`
- 포커스: `border-color: accent-primary`, `outline: none`, `box-shadow: 0 0 0 2px accent-light`
- 패딩: `space-sm`
- 텍스트: `color: ink-primary`, body 크기

### 상태 배지
- Success: `background: success-light`, `color: success`, `padding: space-xs space-sm`, `radius: radius-sm`, `font-weight: 500`, `font-size: 12px`
- Caution: `background: caution-light`, `color: caution`, 동일
- Critical: `background: critical-light`, `color: critical`, 동일

### 시맨틱 하이라이트
- 근거 표시 `[D]`, `[A]`, `[B]`: `font-family: mono`, `font-size: 12px`, `color: accent-primary`, `background: accent-light`, `padding: 2px 4px`, `radius: 2px`
- 중요 텍스트: `font-weight: 600`, `color: ink-primary`

## 레이아웃

### 페이지 그리드
- 최대 너비: 1200px
- 여백(좌우): `space-2xl` (48px, 모바일에서 `space-md` 24px)
- 섹션 너비: 주로 1개 컬럼 (내용 중심). 2열은 최대한 피함.
- 모바일(< 768px): 1열, 여백 축소, 텍스트 크기 유지.

### 색상 적용 규칙
- 모든 텍스트는 기본 `ink-primary`(`#1A1816`). 절대 순검정(#000000) 쓰지 않음.
- 배경 최소화: 대부분 `ground-primary`. 필요시에만 `ground-secondary`.
- Accent는 **CTA(버튼), 링크, 강조 1개만**에 쓰기. 색상 폭발 금지.
- Semantic 색상은 의미 있을 때만(경고, 성공 등).

## Voice

- **톤**: 시니어 컨설턴트가 보고하는 내부 메모 같음. 간결하고 단정.
- **문체**: 명령조 최소화. "확인하세요" → "확인해 주세요" or "다음을 확인하고 진행합니다".
- **구조**: 불릿 사용, 번호 사용은 절차 때만.
- **데이터**: 모든 수치 옆에 근거(`[D]`/`[A]`/`[B]`). 추측 금지.
- **호출**: "지금 시작" 같은 긍정 메시지보다, "90일 로드맵 확인", "AI 워크플로우 설계" 같은 명확한 액션.

## Anti-slop Checklist

다음 항목은 명시적으로 금지됩니다:

- [ ] Purple→Blue 그라데이션 히어로 (#667eea→#764ba2 금지)
- [ ] Cream 배경(#F4F1EA) + Serif + Terracotta 조합
- [ ] Tailwind 기본 팔레트를 그대로 쓰기 (indigo-500 등)
- [ ] Inter / Space Grotesk를 주 폰트로 (Pretendard 필수)
- [ ] 모든 카드에 액센트 바(colored left border) 추가
- [ ] 이모지를 섹션 마커 또는 기능 아이콘으로
- [ ] 전부 가운데 정렬
- [ ] rounded-lg를 기본값으로 (radius-md 8px 사용)
- [ ] 화려한 아이콘 세트(Font Awesome 직관 없이)
- [ ] 그림자 과다(subtle만)

## 측정 환경

- 검사기: `scripts/slop_check.mjs` (Node 22+)
- 색상 추출: `scripts/extract_palette.py` (Python 3 + Pillow)
- 사이트 토큰: `scripts/site_tokens.mjs` (Chrome DevTools Protocol 필요 시)

**검사 결과 없음**: 로컬 환경에서 `slop_check.mjs`를 돌리지 못했으므로 이 문서의 규칙을 소스와 한 줄씩 대조했습니다. 배포 후 CI/CD 검사기 추가 예정.

---

마지막 수정: 2025-01-01
작성자: 10년+ 경력 프로덕트 디자이너
