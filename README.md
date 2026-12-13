# 3중 수익 파이프라인 & AI 워크플로우 도출 프롬프트

> 1인 기업, 소상공인, 전문직, 코치·강사, 중소 B2B 사업자의 수익 구조를 체계적으로 재설계하고, 90일 안에 실행할 수 있는 AI 자동화 워크플로우를 도출하는 프롬프트 모음입니다.

**🌐 웹사이트:** [revenue-pipeline-designer-web](https://syseo0107.github.io/revenue-pipeline-designer-web/)

---

## 🎯 이 프로젝트는 무엇인가

이 프롬프트는 "좋은 아이디어를 많이 제시하는" 일반 컨설팅과 다릅니다.
- ✅ 마리너 본인이 실제로 90일 안에 실행할 수 있는 구조만 제시합니다
- ✅ 모든 주장에 근거([D]/[A]/[B])를 붙입니다
- ✅ 마리너 본인의 시간, 예산, AI 활용 수준을 초과하는 제안을 하지 않습니다
- ✅ 새로 만드는 것보다 이미 가진 자산을 먼저 활용합니다

## 📋 출력 결과 (10가지)

프롬프트를 실행하면 다음을 얻습니다:

1. **한 줄 결론** — "이 마리너 본인은 ○○ 병목 때문에 ○○에 머물러 있다..."
2. **진단 요약** — 현재 수익 구조, 병목, 자산 Top 3
3. **3중 수익 파이프라인** — P1(진입형) → P2(핵심형) → P3(자산형)
4. **매출 시뮬레이션** — 3개 시나리오(보수/기준/공격) × 90일/12개월
5. **AI 워크플로우** — 각 파이프라인별 자동화할 작업과 도구
6. **90일 로드맵** — 기간별 핵심 과제, 산출물, 담당, 완료 기준
7. **KPI 대시보드** — 각 파이프라인별 선행·후행 지표
8. **리스크 대응** — 상위 3개 리스크와 조기 경보, 대응책
9. **추가 확인 질문** — 분석 정확도를 높일 질문 최대 5개
10. **컨설턴트 전용 노트** — 미팅 메시지, 반발 지점, 불확실한 가정

---

## 🚀 빠른 시작

### 1단계: 프롬프트 복사
```bash
# prompt.md 파일을 복사하거나, 아래에서 직접 복사
cat prompt.md
```

### 2단계: 마리너 본인 데이터 준비
```bash
# templates/client-intake-form.md를 마리너 본인에게 보냅니다
# 마리너 본인이 7가지 입력 항목을 채워 회신합니다
```

### 3단계: AI에서 분석 실행
```
Claude / ChatGPT / Gemini에 프롬프트 + 마리너 본인 데이터를 붙여넣고 실행합니다.
```

### 4단계: 결과 정리
```bash
# templates/analysis-output.md를 열어서
# AI 출력을 10가지 섹션에 맞춰 정리합니다
```

---

## 📁 파일 구조

```
revenue-pipeline-designer-web/
├── index.html                          # 웹페이지 (보는 것)
├── DESIGN.md                           # 디자인 시스템 (프로덕트 디자이너 검수 완료)
├── prompt.md                           # 전체 프롬프트 원문
├── templates/
│   ├── client-intake-form.md          # 마리너 본인 사전 진단 양식 (마리너 본인에게 보낼 것)
│   ├── analysis-output.md             # AI 분석 결과 출력 템플릿
│   ├── 90day-roadmap.xlsx             # 로드맵 (Excel)
│   └── pipeline-mapping.pdf           # 파이프라인 매핑 시트
├── resources/
│   ├── ai-workflow-catalog.md         # 8가지 비즈니스 타입별 AI 워크플로우 사례
│   └── case-studies.md                # (예정) 실제 분석 사례 모음
└── README.md                          # 이 파일
```

---

## 🎯 비즈니스 타입별 사용 사례

**8가지 타입별 추천 AI 워크플로우:** [`resources/ai-workflow-catalog.md`](resources/ai-workflow-catalog.md)

### Type 1. 코칭·컨설팅 (1:1 또는 그룹)
체험권 → 프로그램 → 멤버십

### Type 2. SaaS / 디지털 제품
무료 평가판 → 연간 구독 → 엔터프라이즈/파트너

### Type 3. 온라인 강의
무료 샘플 → 풀 과정 → 멤버십

### Type 4. 프리랜서 / 에이전시
무료 진단 → 풀 프로젝트 → 월간 리테이너

### Type 5. 뷰티 / 웰니스 / 헬스 코칭
초기 상담 → 개인 맞춤 프로그램 → 멤버십

### Type 6. B2B 엔터프라이즈 영업
화이트페이퍼 → 맞춤 솔루션 → 계약 확대/얼라이언스

### Type 7. E-커머스 / 직구 브랜드
SNS + 리드 매그넷 → 반복 구매 → 로열티 프로그램

### Type 8. 로컬 서비스 (가정방문, 소개팅, 피트니스 등)
무료 상담 → 풀 서비스 → 월간 구독

---

## 📊 프롬프트 특징

### ✅ 근거 중심 분석
모든 주장에 출처를 붙입니다:
- `[D]` = 입력 데이터에서 나온 사실
- `[A]` = 합리적 가정 (이유 한 줄 포함)
- `[B]` = 업계 벤치마크 (범위 + 검증 필요)

### ✅ 제약을 우선하는 설계
- 대표 가용 시간을 초과하지 않습니다
- 예산 범위 내에서만 제안합니다
- AI 활용 수준(1~5)을 고려한 도구만 추천합니다

### ✅ 하나의 마리너 본인 흐름
- P1 → P2 → P3가 같은 마리너 본인의 상승 경로입니다
- 세 개의 별개 사업이 아닙니다

### ✅ 자기 검증 체크리스트
출력 전에 아래를 모두 확인합니다:
- [ ] 대표 가용 시간이 입력을 넘지 않는가?
- [ ] 초기 투자가 예산 안에 있는가?
- [ ] 세 파이프라인이 연결되는가?
- [ ] 모든 수치에 근거가 있는가?
- [ ] AI 활용 수준으로 운영 가능한가?

---

## 🛠️ 도구 추천

### AI 도구
- **ChatGPT / Claude / Gemini** — 텍스트 생성 (필수)
- **Claude 3 Opus 이상** — 긴 맥락 처리 최고 (권장)

### 자동화 도구
- **Zapier / Make** — 이메일, 메시지 자동화
- **Calendly / Acuity** — 예약 자동화
- **Typeform / Google Forms** — 데이터 수집

### 콘텐츠 최적화
- **Surfer SEO** — SEO 최적화 블로그
- **Descript** — 영상 편집 & 트랜스크립트

---

## 📖 사용 방법 (상세 가이드)

### Step 1. 마리너 본인 데이터 수집 (1주)
1. `templates/client-intake-form.md`를 마리너 본인에게 보냅니다
2. 마리너 본인이 [입력 1~7]을 채워 회신하도록 요청합니다
3. 미팅 1주일 전에 받으면 충분합니다

### Step 2. 프롬프트 준비 (30분)
1. `prompt.md` 전체를 복사합니다
2. 맨 아래 "여기에 마리너 본인 사전 진단 데이터 붙여넣기"에 마리너 본인 입력을 붙입니다
3. 필요하면 맥락을 추가합니다

### Step 3. AI에서 분석 실행 (10~30분)
1. Claude / ChatGPT 등에서 프롬프트를 실행합니다
2. 토큰이 부족하면 프롬프트를 2~3개로 나눠서 실행합니다:
   - 파트 1: 진단 (Step 1-3)
   - 파트 2: 워크플로우 & 로드맵 (Step 4-5)

### Step 4. 결과 검증 (1시간)
1. `templates/analysis-output.md` 템플릿을 열어서
2. AI 출력을 10가지 섹션에 맞춰 정리합니다
3. 위 체크리스트를 확인합니다

### Step 5. 마리너 본인 미팅 (1시간)
1. 결과를 마리너 본인과 함께 검토합니다
2. "이 가정이 틀렸다" / "이 숫자가 아니다" 지적 시 그 부분만 수정해서 재실행합니다
3. 한 두 번의 반복은 정상입니다

### Step 6. 로드맵 착수
1. 양쪽이 동의하면 90일 로드맵으로 첫 주를 시작합니다
2. 매주 진행 상황을 추적합니다

---

## 📝 분석 원칙 (반드시 지킬 것)

| 원칙 | 위반 사례 |
|---|---|
| **근거 표기** | "전환율은 보통 15%입니다" (근거 없음) ✗ |
| **지어내지 않기** | "월 마리너 본인 20명 × 100만원 = 2천만 원" (입력 없는 수치) ✗ |
| **제약 우선** | 주 10시간 가용인데 "주 20시간 콘텐츠 제작" ✗ |
| **기존 자산 우선** | 마리너 본인 100명이 있는데 "새로 1000명 리스트 만들기" ✗ |
| **하나의 흐름** | P1은 저가 상품, P2는 1:1, P3는 별개 사업 ✗ |
| **단정과 선택** | "A, B, C 3가지 방법이 있습니다" (선택 미루기) ✗ |

---

## 📄 라이선스

**MIT License** — 자유롭게 사용, 수정, 배포할 수 있습니다.

```
Copyright (c) 2025 Revenue Pipeline Designer Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🤝 기여 & 개선

이 프롬프트를 사용하면서 발견한 점이나 개선안이 있으면:
1. [GitHub Issues](https://github.com/syseo0107/revenue-pipeline-designer-web/issues)에 올려주세요
2. 또는 [PR](https://github.com/syseo0107/revenue-pipeline-designer-web/pulls)을 보내주세요

예상 개선안:
- [ ] 더 많은 비즈니스 타입 추가
- [ ] 실제 분석 사례 모음
- [ ] 한국 시장 벤치마크 데이터
- [ ] 다국어 지원

---

## ❓ 자주 묻는 질문

**Q. 이 프롬프트는 무료인가요?**  
A. 네, 완전 무료입니다. MIT License로 공개됩니다.

**Q. 어떤 AI 모델을 써야 하나요?**  
A. Claude 3 Opus 이상을 권장합니다. GPT-4, Gemini Advanced도 충분합니다.

**Q. 토큰이 부족하면 어떻게 하나요?**  
A. 프롬프트를 2~3개로 나눠서 실행하면 됩니다.

**Q. 이미 있는 사업에 적용할 수 있나요?**  
A. 네, 오히려 그런 경우에 더 효과적입니다.

**Q. 얼마나 자주 다시 분석하면 좋나요?**  
A. 처음 90일은 월 1회, 그 이후는 분기별 또는 필요할 때.

---

## 🔗 관련 자료

- 🌐 [웹사이트](https://syseo0107.github.io/revenue-pipeline-designer-web/)
- 📄 [프롬프트 전문](prompt.md)
- 📋 [마리너 본인 사전 진단 템플릿](templates/client-intake-form.md)
- 📊 [AI 워크플로우 카탈로그](resources/ai-workflow-catalog.md)
- 📑 [AI 분석 결과 템플릿](templates/analysis-output.md)

---

## 👋 연락처

이 프로젝트에 대한 의견, 제안, 질문이 있으면:
- [Issues](https://github.com/syseo0107/revenue-pipeline-designer-web/issues)로 의견을 주세요
- 또는 [PR](https://github.com/syseo0107/revenue-pipeline-designer-web/pulls)로 직접 개선해 주세요

---

**더 나은 실행을 위해 만들어졌습니다.**

Made with ❤️ by experienced consultants & product designers  
© 2025 Revenue Pipeline Designer
