# 상세 자료 조사·검증 SKILL 72종

**v1.0 | 2026-12-11 | 한국어 지침**

Gemini 24종, Claude 24종, GPT 24종. 총 72개 `SKILL.md`를 한 아카이브에 수록했다. 토목·구조공학에 특화된 심층 조사와 범용 자료 탐색에 사용할 수 있다. 각 파일은 공통 원칙, 실행 환경 지침, 기능별 절차, 실패 조건, 산출물, 예시, 완료 검사를 포함한다.

## 우선 사용하는 방법

1. 압축을 풀고 해당 플랫폼 폴더의 `01_상세자료조사_총괄/deep-research-master/SKILL.md`를 먼저 등록하거나 현재 대화에 첨부한다. 이 파일만으로도 전체 조사 흐름을 적용할 수 있게 구성했다.
2. 필요한 경우 분야별 스킬(설계기준·논문·수식·제원·법령·시공 등) 및 검수 스킬(출처·인용·반증·종합감사 등)을 선택한다. 반드시 24개를 모두 활성화해야 하는 구조는 아니다.
3. 대화에 첨부하는 방법: “첨부한 SKILL.md를 적용해 [조사 주제]를 조사하라. 기준일은 [일자], 적용 국가/기관은 [대상], 필요한 원문·판본·조건·수치·반대 근거를 확인하고 MD 보고서와 출처/미확인 목록을 제공하라.”
4. 상시 등록은 아래 방법을 참고한다. 계정·버전·관리 정책에 따라 기능 차이가 있을 수 있다. 같은 스킬 ID의 여러 플랫폼 변형을 동일 등록 폴더/네임스페이스에 복사하지 않는다. 플랫폼별 파일은 동일 기능을 수행하지만 환경 지침이 다르다.

## 구성 및 설치 참고

- `GEMINI/<번호_한글기능>/<스킬명>/SKILL.md`: Gemini 앱 / CLI / Antigravity용.
- `CLAUDE/<번호_한글기능>/<스킬명>/SKILL.md`: Claude 웹 / Claude Code용.
- `GPT/<번호_한글기능>/<스킬명>/SKILL.md`: ChatGPT / Codex용.
- `RESEARCH_TEMPLATES.md`: 조사 기록·근거 대장·최종 보고서 템플릿(선택).
- `VALIDATION.md`: 패키지 정적 검증 결과 및 한계.

**이 ZIP은 배포/보관용 전체 묶음이다.** 개별 스킬을 등록하려면 압축을 풀고 한글 분류 폴더 안의 영문 스킬 ID 폴더를 사용한다. 전체 ZIP을 단일 스킬 업로드 파일로 등록하는 구성은 아니다. 모든 스킬은 추가 파일 없이 읽을 수 있는 지침형으로 작성했다. 별도 실행 스크립트, API 키, 패키지 설치, 자동 다운로드 기능은 제공하거나 요구하지 않는다.

| 환경 | 등록 방법 참고 |
|---|---|
| Gemini 웹 앱 | 스킬 만들기/업로드에서 개별 `SKILL.md` 또는 그 파일이 루트에 있는 개별 폴더/ZIP을 선택. 공식 도움말상 등록 스킬은 별도 Deep Research 기능과 아직 함께 작동하지 않음. Deep Research에는 지침 본문을 직접 제공하는 방법을 검토하되 자동 적용 보장 없음. |
| Gemini CLI | 해당 스킬 폴더를 작업공간 `.gemini/skills/` 또는 `~/.gemini/skills/` 아래에 설치. `.agents/skills/` 별칭도 공식 문서에서 지원. 현재 버전/권한 확인. |
| Antigravity | 작업공간 `.agents/skills/<스킬명>/SKILL.md`, 글로벌 `~/.gemini/config/skills/<스킬명>/SKILL.md`. 원격 세션은 로컬 등록과 구분. |
| Claude 웹 | 한글 분류 폴더 안의 영문 스킬 ID 폴더를 개별 ZIP으로 압축(스킬명 폴더가 ZIP 루트 항목), 현재 Plugins/Skills 업로드 메뉴에서 선택. 제품 버전에 따른 메뉴 차이 확인. |
| Claude Code | 작업공간 `.claude/skills/<스킬명>/SKILL.md` 또는 개인 `~/.claude/skills/<스킬명>/SKILL.md`. |
| ChatGPT | Plugins 디렉터리의 Skills에서 업로드/생성 기능을 사용(이용 가능한 계정 및 관리자 정책에 한함). 현재 업로드 형식 요구에 따라 개별 파일/폴더를 등록한다. |
| Codex | 작업공간 `.agents/skills/<스킬명>/SKILL.md` 또는 개인 `~/.agents/skills/<스킬명>/SKILL.md`. |

## 24개 기능 목록

| 번호 | 스킬 ID | 역할 |
|---:|---|---|
| 01 | `deep-research-master` | 상세 자료 조사 총괄 |
| 02 | `research-scope-analysis` | 조사 범위 및 요구사항 분석 |
| 03 | `research-query-generation` | 검색어 생성 및 확장 |
| 04 | `multilingual-research` | 다국어 전문자료 검색 |
| 05 | `advanced-web-search` | 정밀 웹 검색 |
| 06 | `primary-source-retrieval` | 1차 원본 자료 확보 |
| 07 | `source-credibility-check` | 출처 신뢰성 및 적용성 검증 |
| 08 | `citation-verification` | 인용·DOI·URL 검증 |
| 09 | `reference-chain-research` | 참고문헌 및 후속 연구 추적 |
| 10 | `civil-engineering-research` | 토목공학 전문자료 조사 |
| 11 | `structural-engineering-research` | 구조공학 전문자료 조사 |
| 12 | `engineering-code-research` | 국내외 설계기준 및 시방서 조사 |
| 13 | `law-regulation-research` | 법령·규정 및 행정지침 조사 |
| 14 | `academic-paper-research` | 학술논문 및 실험 연구 조사 |
| 15 | `engineering-formula-research` | 설계식·이론식 조사 및 검증 |
| 16 | `product-specification-research` | 제조사·제품·재료 제원 조사 |
| 17 | `construction-method-research` | 공법 및 시공사례 조사 |
| 18 | `failure-case-research` | 사고·파괴·실패 사례 조사 |
| 19 | `pdf-technical-data-extraction` | PDF·표·수식·도면 기술자료 추출 |
| 20 | `research-cross-validation` | 다중 자료 교차 검증 |
| 21 | `conflicting-evidence-analysis` | 상충 근거 및 모순 분석 |
| 22 | `research-hallucination-prevention` | 환각·허위 출처 방지 |
| 23 | `research-data-management` | 원본 자료·검색 이력 관리 |
| 24 | `research-final-audit` | 최종 조사 보고서 및 근거 감사 |

## 공식 규격 및 플랫폼 참고 문서

아래 문서는 패키지 작성 시 플랫폼 형식/등록 방식/제약을 확인하기 위한 자료이며, 향후 개정될 수 있다. 검색 스킬 실행 시 해당 시점의 기술·설계 원문을 별도로 검색하고 검증해야 한다.

- Agent Skills 규격: https://agentskills.io/specification
- Gemini 앱 스킬 업로드: https://support.google.com/gemini/answer/17094296?hl=ko
- Gemini 앱 스킬과 다른 기능의 호환성: https://support.google.com/gemini/answer/18560919?hl=en
- Gemini CLI 스킬: https://geminicli.com/docs/cli/skills/
- Antigravity 스킬 및 경로: https://antigravity.google/docs/commands/learn/ , https://antigravity.google/docs/ide/skills?authuser=002
- Claude 웹 스킬: https://support.claude.com/en/articles/12512180-use-skills-in-claude , https://support.claude.com/ko/articles/12512198-맞춤-스킬을-만드는-방법
- Claude Code: https://code.claude.com/docs/en/skills
- ChatGPT: https://help.openai.com/en/articles/20001066-skills-in-chatgpt
- Codex: https://learn.chatgpt.com/docs/build-skills

## 검증 및 적용 한계

- 이 묶음은 지침형 Agent Skills 파일이며 검색 엔진·웹 브라우저·OCR·유료 DB·계산기·파일 편집 기능을 자체적으로 추가하지 않는다.
- 원문 접근 및 자료 검색·분석은 실행 환경의 도구 및 권한에 따라 제한될 수 있다. 환각 방지 규칙은 오류를 줄이기 위한 것이며 무오류·전수 조사·자동 실행을 보증하지 않는다.
- 개별 플랫폼 계정에 설치하거나 실제 조사 질문으로 전체 런타임을 실행한 검증은 하지 않았다. 문서 구조/메타데이터/내용/압축 무결성 등 정적 검증 범위는 `VALIDATION.md`를 참조한다.
- 출처별 권위는 목적에 따라 달라지므로 등급만으로 기계적으로 판정하지 않도록 했다. 실제 설계기준의 조항과 제원 데이터는 포함하지 않고 조사 시 원문 확인을 요구한다.
