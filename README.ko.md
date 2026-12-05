# Model to Architecture Infographic

[简体中文](./README.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [**한국어**](./README.ko.md)

AI Agent(Claude Code, Codex, Cursor, Antigravity 등)를 위한 오픈소스 스킬입니다. 비정형 문서, 시스템 설계, 비즈니스 프로세스 또는 방법론을 **「4차원 논리 분해 → 비주얼 생성 → 품질 자체 점검」** 워크플로를 통해 **ByteByteGo 스타일의 모던 벡터 기술 아키텍처 인포그래픽**으로 안정적으로 변환합니다.

> AI가 아키텍처 다이어그램을 직접 그릴 때 흔히 겪는 세 가지 문제를 해결합니다. **글자 깨짐**, **고립된 모듈만 있고 판단의 클로즈드 루프가 없음**, 그리고 **"카드에 글자가 적으면 디테일을 이해할 수 없고, 많으면 화면이 지저분해진다"는 압축의 역설**입니다.

![데모 미리보기: 모듈을 클릭해 ELI5를 확인하는 인터랙티브 아키텍처 다이어그램](./examples/demo-preview.gif)

---

## 핵심 기능

- **먼저 모델링, 그다음 그리기(4차원 논리 분해)**:긴 원문을 캔버스에 그대로 밀어 넣지 않고, 먼저 「메타 정보 / 핵심 컴포넌트(3–6장) / 메인 플로우와 다이아몬드 판단 클로즈드 루프 / 전역 지원 레이어(좌측 거버넌스 세로 바 + 하단 옵저버빌리티 가로 바)」를 추출합니다.
- **두 가지 경로를 필요에 따라 출력**:
  - **경로 A(AI 드로잉 프롬프트)**:구조화된 프롬프트 템플릿에 입력하고 글자 수를 엄격하게 제한(카드당 15–25자). 위챗 공식 계정, 샤오홍슈, PPT용 이미지를 빠르게 만들기에 적합합니다.
  - **경로 B(단일 파일 무의존성 HTML/SVG)**:100% 정확한 중국어, 오탈자 없음, 더블 클릭으로 바로 열림. 원클릭 **SVG 다운로드**(Figma/PPT에서 재편집)와 **2x 고해상도 PNG 내보내기**를 기본 제공합니다.
- **표면과 이면의 레이어링(정적 공유 + 클릭으로 ELI5)**:
  - **표면은 깔끔하게**:캔버스는 100% 깔끔한 ByteByteGo 스타일을 유지하여, 내보낸 정적 이미지에 방해 요소가 전혀 없습니다.
  - **이면은 펼치기**:모듈 카드, 다이아몬드 판단 노드, 지원 레이어를 클릭하면 가벼운 오버레이가 열려 **추가 사용 설명 + 🧸 5살 버전(ELI5) 생활 비유 + "오해하지 마세요"/경계 알림**을 확인할 수 있습니다.

---

## 미리보기와 대표 사례 갤러리

아래 4개 사례는 모두 이 스킬의 **경로 B**로 직접 생성한 것입니다(단일 파일 무의존성 HTML, 더블 클릭으로 열어 인터랙션과 내보내기 가능):

### 사례 1 · AI 엔지니어링: 「아키텍처 다이어그램 한 장으로 모든 AI Agent 이해하기」

AI 개발자, 기술 블로거, 아키텍처 문서에 적합 — [인터랙티브 예시 열기 (ai-agent-architecture.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-agent-architecture.html)

| 깔끔한 정적 아키텍처 다이어그램(원클릭 2x PNG 내보내기) | 모듈을 클릭해 추가 설명 + 🧸 ELI5 오버레이 |
| :---: | :---: |
| ![AI Agent 정적 아키텍처 다이어그램](./examples/ai-agent-static.png) | ![AI Agent ELI5 오버레이](./examples/ai-agent-eli5.png) |

### 사례 2 · B2B 비즈니스: 「AI 스마트 고객센터: 인간-AI 협업과 티켓 클로즈드 루프 아키텍처」

프로덕트 매니저, 솔루션 아키텍트, 보고용 PPT에 적합 — [인터랙티브 예시 열기 (ai-customer-service.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/ai-customer-service.html)

| 깔끔한 정적 아키텍처 다이어그램(원클릭 2x PNG 내보내기) | 다이아몬드 판단을 클릭해 추가 설명 + 🧸 ELI5 오버레이 |
| :---: | :---: |
| ![AI 스마트 고객센터 정적 아키텍처 다이어그램](./examples/ai-customer-service-static.png) | ![AI 스마트 고객센터 ELI5 오버레이](./examples/ai-customer-service-eli5.png) |

### 사례 3 · 콘텐츠와 방법론: 「고품질 심층 장문 글의 SOP 생산 클로즈드 루프」

지식 창작자, 강사, PKM 사용자에 적합 — [인터랙티브 예시 열기 (longform-writing-sop.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/longform-writing-sop.html)

| 깔끔한 정적 아키텍처 다이어그램(원클릭 2x PNG 내보내기) | 모듈을 클릭해 추가 설명 + 🧸 ELI5 오버레이 |
| :---: | :---: |
| ![장문 글쓰기 SOP 정적 아키텍처 다이어그램](./examples/longform-writing-sop-static.png) | ![장문 글쓰기 SOP ELI5 오버레이](./examples/longform-writing-sop-eli5.png) |

### 사례 4 · 메타 사례: 「인포그래픽 × 인터랙티브 인지 랩: 두 스킬의 핵심 개념」

이 스킬로 복잡한 개념과 프레임워크의 관계를 정리하는 방법을 보여줍니다 — [인터랙티브 예시 열기 (demo.html)](https://ranchogao.github.io/model-to-architecture-infographic/examples/demo.html)

| 깔끔한 정적 아키텍처 다이어그램(원클릭 2x PNG 내보내기) | 모듈을 클릭해 추가 설명 + 🧸 ELI5 오버레이 |
| :---: | :---: |
| ![두 스킬 핵심 개념 정적 아키텍처 다이어그램](./examples/preview-static.png) | ![두 스킬 핵심 개념 ELI5 오버레이](./examples/preview-eli5.png) |

---

## 빠른 설치

### 방법 1: `skills` CLI로 한 줄 설치(권장)

```bash
npx skills add RanchoGao/model-to-architecture-infographic
```

Claude Code, Codex, Cursor, Antigravity 등 Agent Skills 사양을 지원하는 도구에 자동으로 설치됩니다.

### 방법 2: 수동 설치

이 저장소의 `SKILL.md`와 `references/` 폴더를 전역 스킬 디렉터리(예: `~/.agents/skills/model-to-architecture-infographic/` 또는 `~/.claude/skills/model-to-architecture-infographic/`)에 복사하면 됩니다.

---

## 사용 예시

설치가 끝나면 대화에서 문서, 메모, 아이디어를 Agent에게 바로 보내고 아래와 같은 지시를 덧붙이면 실행됩니다:

- **인터랙티브하고 내보낼 수 있는 단일 파일 HTML/SVG를 바로 생성**:
  > `model-to-architecture-infographic`로 이 RAG 아키텍처 문서를 4차원 모델로 분해하고, 경로 B로 클릭해서 ELI5 설명을 볼 수 있는 단일 파일 HTML 아키텍처 다이어그램을 생성해 줘.
- **AI 드로잉 프롬프트를 빠르게 생성(위챗 공식 계정 / 샤오홍슈 삽화에 적합)**:
  > `model-to-architecture-infographic`의 경로 A로 이 AI Agent 워크플로를 3:4 세로형 ByteByteGo 스타일 아키텍처 이미지 생성 프롬프트로 정리해 줘.
- **논리를 먼저 확인한 뒤 생성**:
  > 먼저 `model-to-architecture-infographic`의 1단계에 따라 4차원 모델링 분해 목록을 보여 줘. 내가 확인하면 그다음 벡터 다이어그램을 생성해 줘.

---

## 저장소 구조

```text
model-to-architecture-infographic/
├── SKILL.md                          # 스킬 본체 정의(4차원 모델링 + 두 경로 워크플로 + 자체 점검)
├── references/
│   ├── image-prompt-template.md      # 경로 A: 8색 역할 매핑 표와 AI 드로잉 프롬프트 템플릿
│   └── svg-html-spec.md              # 경로 B: 디자인 토큰, 벡터 사양, 표면/이면 레이어 ELI5 오버레이 사양
├── examples/
│   ├── ai-agent-architecture.html    # 사례 1: AI Agent 범용 아키텍처(미리보기 이미지 2장 포함)
│   ├── ai-customer-service.html      # 사례 2: AI 스마트 고객센터 인간-AI 협업 클로즈드 루프(미리보기 이미지 2장 포함)
│   ├── longform-writing-sop.html     # 사례 3: 심층 장문 글쓰기 SOP 클로즈드 루프(미리보기 이미지 2장 포함)
│   └── demo.html                     # 사례 4: 두 스킬 핵심 개념 관계도(미리보기 이미지 2장 포함)
├── README.md                         # 중국어 간체
├── README.en.md                      # 영어
├── README.ja.md                      # 일본어
├── README.ko.md                      # 한국어
└── LICENSE
```

---

## 라이선스

[MIT](./LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
