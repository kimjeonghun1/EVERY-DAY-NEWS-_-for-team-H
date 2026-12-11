# 토목 번역 스킬 모음 — 한글 안내

| 폴더 | 쓰는 곳 | 스킬 수 |
|---|---|---|
| 클로드용 | Claude 앱·Claude Code | 16개 (01~16) |
| GPT용 | ChatGPT·Codex | 16개 (01~16) |
| 제미나이용 | Gemini 앱(Gem)·Antigravity 앱·Antigravity CLI | 26개 (01~16 + 제미나이 전용 17~26) |

- 폴더 하나가 스킬 하나이고, 그 안의 `SKILL.md`가 본문입니다. 번호는 작업 순서입니다.
- 같은 번호의 스킬은 세 폴더에서 본문이 같고, 마지막 '운용 메모' 절만 플랫폼에 맞게 다릅니다.
- SKILL.md 맨 위의 `name`(영문)이 프로그램이 인식하는 스킬 이름입니다. 등록할 때 폴더 이름 때문에 인식이 안 되면, 그 폴더 이름만 아래 표의 영문 이름으로 바꿔서 넣으세요.
- Gemini CLI는 2026년 6월 18일 개인 사용자 서비스가 끝나 Antigravity CLI(명령어 `agy`)로 바뀌었습니다. 제미나이용 스킬은 Antigravity CLI 기준으로 적혀 있습니다.

## 스킬 목록
| 폴더 | 스킬 이름(name) | 하는 일 |
|---|---|---|
| 01_준비_원본조사 | civil-prep-source | 쪽수·인쇄 쪽번호·숨은 요소를 조사하고 배치 계획을 세움 |
| 02_준비_스캔도면판독 | civil-prep-ocr | 스캔본·도면 글자 판독, 흐린 글자는 [불확실] 표시 |
| 03_준비_용어집관리 | civil-prep-glossary | 한·영·베 용어를 근거·버전과 함께 확정 |
| 04_준비_배치관리 | civil-prep-batch | 10~20쪽 배치 대장, 경계 처리, 중단 후 재개, 작업 분담 |
| 05_번역_베트남어→한국어 | civil-translate-vi-ko | 베트남어 토목 문서를 원본 양식 그대로 10~20쪽씩 완역 |
| 06_번역_영어→한국어 | civil-translate-en-ko | 영어 토목 문서(FIDIC 계약·시방서·도면 등) 완역 |
| 07_번역_한국어→베트남어 | civil-translate-ko-vi | 성조까지 정확한 베트남어로 완역 |
| 08_번역_한국어→영어 | civil-translate-ko-en | shall 문체와 국제 실무 용어로 완역 |
| 09_번역_표내역서 | civil-translate-tables | 표·내역서·엑셀을 행·열·숫자·수식 그대로 칸 단위 번역 |
| 10_제작_원본양식번역본 | civil-make-layout | 번역문을 원본 같은 자리에 넣은 Word·Excel·PPT·PDF 번역본 |
| 11_제작_좌우대조본 | civil-make-bilingual | 왼쪽 원본·오른쪽 번역 대조 PDF (A4 세로 → A3 가로) |
| 12_검수_완역 | civil-qa-coverage | 누락·추가·중복·미번역 찾기 |
| 13_검수_수치기호 | civil-qa-numbers | 숫자·단위·부등호·기준 코드·철근 표기 대조 |
| 14_검수_의미 | civil-qa-meaning | 의무·금지·조건·주체·경계값(이상·초과·이하·미만) 대조 |
| 15_검수_조판 | civil-qa-layout | 대조본·번역 파일의 잘림·겹침·글자 깨짐·숨은 원문 확인 |
| 16_검수_최종판정 | civil-qa-final | 모든 검수 결과를 모아 확정 / 검토용 판정 |
| 17_제미나이_교차검수 | civil-gemini-cross-review | Claude·GPT가 만든 번역을 원본과 직접 대조해 독립 검수 |
| 18_제미나이_지적수정재검 | civil-gemini-issue-loop | 지적 대장 관리, 수정본 재검, 근거가 있을 때만 닫음 |
| 19_제미나이_도면검수 | civil-gemini-drawing-review | 도면을 구역별로 나눠 표제란·주기·라벨·치수 문자 대조 |
| 20_제미나이_전체일관성검수 | civil-gemini-consistency | 문서 전체에서 배치 사이 용어·참조·번호 불일치 찾기 |
| 21_제미나이_CLI배치실행 | civil-gemini-cli-runner | Antigravity CLI(agy)·Antigravity 앱에서 배치를 자동으로 돌리는 규칙 |
| 22_Gem_번역_베트남어→한국어 | civil-gem-vi-ko | Gem 지침 칸에 붙여 넣는 짧은 베→한 번역 지침 |
| 23_Gem_번역_영어→한국어 | civil-gem-en-ko | Gem 지침 칸에 붙여 넣는 짧은 영→한 번역 지침 |
| 24_Gem_번역_한국어→베트남어 | civil-gem-ko-vi | Gem 지침 칸에 붙여 넣는 짧은 한→베 번역 지침 |
| 25_Gem_번역_한국어→영어 | civil-gem-ko-en | Gem 지침 칸에 붙여 넣는 짧은 한→영 번역 지침 |
| 26_Gem_번역검수 | civil-gem-reviewer | Gem 하나로 완역·수치·의미·용어 검수 |

17~26번은 제미나이용 폴더에만 있습니다.

## 작업 순서
- 번역할 때: 01 원본조사 → (02 판독) → 03 용어집 → 04 배치 → 05~08 중 방향 하나(표가 많으면 09 함께) → 10 번역본 → 11 대조본 → 12~15 검수 → 16 최종판정
- 제미나이를 검수자로 쓸 때: 17 교차검수 → 18 지적·수정 재검 → (도면이면 19) → 20 전체 일관성 → 16 최종판정

## 쓰는 법 (요약)
- Claude Code: 스킬 폴더를 `%USERPROFILE%\.claude\skills\` 아래에 복사합니다.
- Claude 앱: 설정의 스킬(Skills) 항목에서 스킬 폴더를 ZIP으로 올립니다.
- Antigravity 앱·Antigravity CLI: 스킬 폴더를 `%USERPROFILE%\.gemini\config\skills\`(모든 작업) 또는 작업 폴더의 `.agents\skills\`(그 작업만)에 넣습니다. CLI에서는 `/스킬이름`(예: `/civil-translate-vi-ko`)으로도 부를 수 있고, 넣은 뒤 `/skills reload`를 합니다.
- Gemini 앱(Gem): 22~26번 압축판의 본문을 Gem 지침 칸에 붙여 넣고, 전체판 SKILL.md와 용어집은 지식 파일로 올립니다.
- ChatGPT·Codex: 스킬 기능이 있으면 폴더째 등록하고, 없으면 SKILL.md 본문을 프로젝트 지침이나 GPT 지침에 붙여 넣습니다.
- 자세한 방법은 각 SKILL.md 마지막 '운용 메모' 절에 있습니다.
