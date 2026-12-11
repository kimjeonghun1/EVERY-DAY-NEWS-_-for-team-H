# 정적 검증 보고서

작성 기준일: 2026-12-11

## 완료 확인

| 검사 | 결과 |
|---|---|
| 플랫폼별 스킬 24개, 총 72개, 기능 ID 일치 | 통과 |
| UTF-8, BOM 없음, 잘못된 대체문자/널문자 없음 | 72/72 통과 |
| YAML 파싱, name/description 필드, 이름 형식·길이, 폴더명 일치 | 72/72 통과 |
| 공통 지침, 플랫폼별 환경 지침 및 해당 기능의 전용 절차 일치 | 72/72 통과 |
| 입력·전용절차·실패 조건·출력·예시·체크리스트 존재 | 72/72 통과 |
| 플랫폼 3종의 기능별 절차 공유 및 파일 내용의 서로 다른 환경 변형 | 24/24 기능 통과 |
| Agent Skills 권장 본문 규모(파일당 500줄 미만) | 72/72 통과 |
| ZIP 생성 후 모든 파일 CRC와 원본 바이트 비교 | 통과 (아래 검사 후 배포) |

- 스킬 파일 크기: 13,166~22,146 bytes (UTF-8).
- 전체 스킬 본문 크기: 1,009,119 bytes.
- 같은 기능의 플랫폼 3종은 핵심 규칙과 전용 절차를 공유하고 환경별 실행 규칙을 달리한다. 각 파일은 다른 스킬 또는 추가 파일이 없어도 읽을 수 있다.

## 미실행 및 한계

- Gemini/Claude/ChatGPT의 실제 계정 등록·활성화, CLI/IDE 설치 및 호출, 실제 검색·번역·PDF 추출 등 런타임 성능은 검증하지 않았다.
- 외부 검색·유료 DB·문서 접근·OCR/계산·파일 생성 기능은 각 실행 환경에 따라 달라진다. 스킬이 해당 도구를 설치하거나 제공하지 않는다.
- `RESEARCH_TEMPLATES.md`의 가상 테스트 16개는 향후 실행용 시나리오이며 모델 런타임 테스트 결과가 아니다.
- 설계 기준·법령의 실제 조항, 공식 계수, 제조사 제원 데이터베이스를 포함하거나 검증한 것이 아니다. 실제 업무마다 원문 확인을 요구한다.
- 플랫폼 등록/호환성 관련 공식 문서는 작성 시점에 확인하였고 향후 변경될 수 있다. Gemini 앱의 등록 스킬과 Deep Research 기능의 동시 지원 제한을 README와 Gemini 변형에 반영했다.

## 스킬 파일 무결성 목록

| 파일 경로 | 줄 수 | bytes | SHA-256 |
|---|---:|---:|---|
| `CLAUDE/14_학술논문_실험연구_조사/academic-paper-research/SKILL.md` | 109 | 13516 | `5fd26141dbe576d129b1e555b15c76953351e355f16a02c779ff379441b5ff4f` |
| `CLAUDE/05_정밀_웹_검색/advanced-web-search/SKILL.md` | 109 | 13355 | `04663ecd054b0b7c38e24b145327af8928a21c1fcb1a84a47f3dec8cff973e64` |
| `CLAUDE/08_인용_DOI_URL_검증/citation-verification/SKILL.md` | 109 | 13378 | `dcd3628084b22fd2205527cb77c28642f00c08116bcd795b49ed933bf88f85f7` |
| `CLAUDE/10_토목공학_전문자료_조사/civil-engineering-research/SKILL.md` | 108 | 13635 | `ff4910a31fe39fc7a4c000ee715cbf8c6404fc75e5bd0e5ff87b28d2b87d7e0f` |
| `CLAUDE/21_상충근거_모순분석/conflicting-evidence-analysis/SKILL.md` | 108 | 13382 | `d36ed6d6e30249521e944eca0a711a5a201c554d101f830aeb0952d4f180186b` |
| `CLAUDE/17_공법_시공사례_조사/construction-method-research/SKILL.md` | 108 | 13303 | `a4d806b578710d7aca3412fd63f3c8e4d5914d71dc9c40c2b361f975069f79f4` |
| `CLAUDE/01_상세자료조사_총괄/deep-research-master/SKILL.md` | 166 | 21565 | `8032c173c0107617c1639cd31b49676abe559cb8e65396bde4baf7d07dc815b1` |
| `CLAUDE/12_국내외_설계기준_시방서_조사/engineering-code-research/SKILL.md` | 109 | 13468 | `0fe9c188a7ec36c52cf93335e6baf860bc9846756a63725faaccd205740422ae` |
| `CLAUDE/15_설계식_이론식_검증/engineering-formula-research/SKILL.md` | 108 | 13368 | `c5335420ac463225111ca3ad270df28c61c2ea63e254555bb1540e533b05fbfc` |
| `CLAUDE/18_사고_파괴_실패사례_조사/failure-case-research/SKILL.md` | 108 | 13333 | `37b39928bbf134858dddb1203e5de5e6caba142f659245d0fd6a87788f4bc124` |
| `CLAUDE/13_법령_규정_행정지침_조사/law-regulation-research/SKILL.md` | 109 | 13229 | `cd840a55c48e6e644d805cd076029cbc8004e407ca4968adbc23a0c227f4a1f2` |
| `CLAUDE/04_다국어_전문자료_검색/multilingual-research/SKILL.md` | 108 | 13507 | `58ee03319cdebf3f416eddc00c34b91629a8ba64fb347542e91741a1d16bd116` |
| `CLAUDE/19_PDF_표_수식_도면_자료추출/pdf-technical-data-extraction/SKILL.md` | 108 | 13743 | `fdf7437440c84ddf4ca2f63b98333901252a843143f0ababaa000ce071dbe76b` |
| `CLAUDE/06_원본_자료_확보/primary-source-retrieval/SKILL.md` | 108 | 13413 | `ad5dbabf4d3cc96904a396eaa5e6c3228bdd7db5426a527eeb327d1321d23b09` |
| `CLAUDE/16_제조사_제품_재료_제원_조사/product-specification-research/SKILL.md` | 109 | 13394 | `d1dac9979828aec930f4e709206b89f00af260d2a72d963779b3f298c7f344e1` |
| `CLAUDE/09_참고문헌_후속연구_추적/reference-chain-research/SKILL.md` | 108 | 13166 | `48f6cfa285de9f7accdecc2cd050f13c1261d4d30c54b7f90936a88fac7ec11e` |
| `CLAUDE/20_다중자료_교차검증/research-cross-validation/SKILL.md` | 108 | 13266 | `81bd96a21fac310ac3e502ad4f013835c883a5b84d7a9ff170eb24e172e9c842` |
| `CLAUDE/23_원본자료_검색이력_관리/research-data-management/SKILL.md` | 110 | 13705 | `37f78f0d567150d2a9e67cbcf27b4086072ee87e55dd78ef716accc2cfa3d0a6` |
| `CLAUDE/24_최종_조사보고서_종합검수/research-final-audit/SKILL.md` | 109 | 13774 | `27eb0bb19218301d18c55a3dde04cf03fbce0a9d86e7a7be018040fc58ec8eeb` |
| `CLAUDE/22_환각_허위출처_방지/research-hallucination-prevention/SKILL.md` | 110 | 13586 | `3d286673084725e04536f6a2455212e3a6d5ba735149a1f1deae64c28b1c284d` |
| `CLAUDE/03_검색어_생성_확장/research-query-generation/SKILL.md` | 108 | 13395 | `e206222397b8d1fdca9fac8cd5c57aa144079cd50ff319e493497a75bda4ed88` |
| `CLAUDE/02_조사범위_요구사항_분석/research-scope-analysis/SKILL.md` | 109 | 13368 | `83b8f07084aa374c304976ae115394944e95d3d619b448014ca2975c3f03fa02` |
| `CLAUDE/07_출처_신뢰성_적용성_검증/source-credibility-check/SKILL.md` | 108 | 13429 | `b0e6f8e6e65ad1d359a52e5c9bb4997bbb4568995db2447c55ba5bf93294bb8c` |
| `CLAUDE/11_구조공학_전문자료_조사/structural-engineering-research/SKILL.md` | 108 | 13519 | `ae8ad3039f3b84953bc7fb4a19248382d1945c756c3820f09f9cd96db8dc2e3d` |
| `GEMINI/14_학술논문_실험연구_조사/academic-paper-research/SKILL.md` | 111 | 14097 | `21febb6b429844891909276274b495cffcef54a8c80220c94681918369b6e001` |
| `GEMINI/05_정밀_웹_검색/advanced-web-search/SKILL.md` | 111 | 13936 | `d66c9bf0adcee75f40a730158c4d30948a87504caf9440d5b776f294ae615a20` |
| `GEMINI/08_인용_DOI_URL_검증/citation-verification/SKILL.md` | 111 | 13959 | `d50217b568e26a655759b70478fce6ad7ca1cdff42d1a6f7ed78cf0c4036b2cc` |
| `GEMINI/10_토목공학_전문자료_조사/civil-engineering-research/SKILL.md` | 110 | 14216 | `21c232d4f023510e844ee16d05ca620d9e010d0acdb8840aa956b5f95a97a428` |
| `GEMINI/21_상충근거_모순분석/conflicting-evidence-analysis/SKILL.md` | 110 | 13963 | `ab69112dc8a938071ac6dea08c1ab90fc97b98b6f274591fbc1e8c79de3abb1c` |
| `GEMINI/17_공법_시공사례_조사/construction-method-research/SKILL.md` | 110 | 13884 | `a0169b37d468e779a49f52258f8cd70859cc5f72511acef055827cb6aed340f6` |
| `GEMINI/01_상세자료조사_총괄/deep-research-master/SKILL.md` | 168 | 22146 | `d8e2d6afbbd532c862053416aa4626a41da31e92eebc106ca539ade5dec5d9d2` |
| `GEMINI/12_국내외_설계기준_시방서_조사/engineering-code-research/SKILL.md` | 111 | 14049 | `de2fc06cf2cf608b7efbddb637b06bf77a5624d363c8201869639274beab7822` |
| `GEMINI/15_설계식_이론식_검증/engineering-formula-research/SKILL.md` | 110 | 13949 | `cf895e35860265a266ba3e75eb25fcab237b887fd6b4dad18543bf69fe9a799f` |
| `GEMINI/18_사고_파괴_실패사례_조사/failure-case-research/SKILL.md` | 110 | 13914 | `bec13025dc8101b1517031ed7023ce04454ee2ee186408fbf1734ebc785d31b8` |
| `GEMINI/13_법령_규정_행정지침_조사/law-regulation-research/SKILL.md` | 111 | 13810 | `8ce02c813a7fd971a7dfe353aa00fbc73dd70d1d6e62c4d461d709ce927548c1` |
| `GEMINI/04_다국어_전문자료_검색/multilingual-research/SKILL.md` | 110 | 14088 | `ac8e11873db80a39a33f48b919916fe595a18b3c1e13823c2296eb8b24964648` |
| `GEMINI/19_PDF_표_수식_도면_자료추출/pdf-technical-data-extraction/SKILL.md` | 110 | 14324 | `70b99c72c6036b31e69d8ccdcc79423be8f3a39addbeb8bb6d9067576bd2427e` |
| `GEMINI/06_원본_자료_확보/primary-source-retrieval/SKILL.md` | 110 | 13994 | `085f9b20ca5aae9d91bac64c0b961d650988e200bb819e784a3fabf41e4a7fcc` |
| `GEMINI/16_제조사_제품_재료_제원_조사/product-specification-research/SKILL.md` | 111 | 13975 | `0e2d9f240f4c8e519b6c2346a1843d3d6e222d554d18d199dee712cbedeb5de6` |
| `GEMINI/09_참고문헌_후속연구_추적/reference-chain-research/SKILL.md` | 110 | 13747 | `9f6c907946f74371689e95f4b996a9128e1e20eb75476240792dbde8e9c8eacd` |
| `GEMINI/20_다중자료_교차검증/research-cross-validation/SKILL.md` | 110 | 13847 | `c3d5d5f01ebd5f68687bcae62e19b312ef70fd9e614f22f5218f440b722f76e9` |
| `GEMINI/23_원본자료_검색이력_관리/research-data-management/SKILL.md` | 112 | 14286 | `63eb8ca15bcecd28dd63b5871907b7a762a540c991f2193eede118c8579ac3a0` |
| `GEMINI/24_최종_조사보고서_종합검수/research-final-audit/SKILL.md` | 111 | 14355 | `d1ea99ec92f26ed3b56eec47b488f450983aacf5043b2275f6f0218bcf857102` |
| `GEMINI/22_환각_허위출처_방지/research-hallucination-prevention/SKILL.md` | 112 | 14167 | `fe7314dc803bbf74a4cb32a38398cc4fa4982dc9938d8f9b69685506ee77e36e` |
| `GEMINI/03_검색어_생성_확장/research-query-generation/SKILL.md` | 110 | 13976 | `9a21a0b5ac072317b3894c5a0d2dac5ff6a7c7a2f1337d512e136cf5b8be20eb` |
| `GEMINI/02_조사범위_요구사항_분석/research-scope-analysis/SKILL.md` | 111 | 13949 | `ff2a0e413b7424a369ddb89a9c7023ae075ae0259df56905313752114909e7bb` |
| `GEMINI/07_출처_신뢰성_적용성_검증/source-credibility-check/SKILL.md` | 110 | 14010 | `5e1c5ad3098363b118445cfe1378c4ea54d00c1e136d5864fd697fb157f2fde0` |
| `GEMINI/11_구조공학_전문자료_조사/structural-engineering-research/SKILL.md` | 110 | 14100 | `b71bb7be5e7cc3cc07b1a539cd30cb755c6747d2bb1a8595922ff7d66d8de1a5` |
| `GPT/14_학술논문_실험연구_조사/academic-paper-research/SKILL.md` | 110 | 13632 | `8e2d19268250976d80ed59d0e0c2e883fb6aa2154415830fe603cfe15ec54aed` |
| `GPT/05_정밀_웹_검색/advanced-web-search/SKILL.md` | 110 | 13471 | `8b25c9a0ba3d4604d8deb2ecb20350df6ca46950b5e3eced11736de43988b225` |
| `GPT/08_인용_DOI_URL_검증/citation-verification/SKILL.md` | 110 | 13494 | `ed401deb732a0534f22ec73a5c3e8c3ae20eac3ea7f2d538120367018dbd9d93` |
| `GPT/10_토목공학_전문자료_조사/civil-engineering-research/SKILL.md` | 109 | 13751 | `346770c0147a9c0e33b4349f0cce8991b017d017f7af539a758a2167aa6be9c6` |
| `GPT/21_상충근거_모순분석/conflicting-evidence-analysis/SKILL.md` | 109 | 13498 | `dfd2741705fb34a7e75101d89f35ce9686b4925b8b138e20129c2b719ac7914d` |
| `GPT/17_공법_시공사례_조사/construction-method-research/SKILL.md` | 109 | 13419 | `c12e6c54874e3b371e858bf4d8317d823664e1333f0547f672ddd1c5797af57c` |
| `GPT/01_상세자료조사_총괄/deep-research-master/SKILL.md` | 167 | 21681 | `292855999f82eccc0a3552bb7a52221c8203c5162103dcc6b72c9412c04f3ff0` |
| `GPT/12_국내외_설계기준_시방서_조사/engineering-code-research/SKILL.md` | 110 | 13584 | `c4e3d11336304bcf70427b2053868f92efb3e1f5636d18458df3bd1580b57653` |
| `GPT/15_설계식_이론식_검증/engineering-formula-research/SKILL.md` | 109 | 13484 | `4ae0e0af5ca6a381e04700c0e31ae7a0dcf607f4a1df8c0fd804b5e25cc992a6` |
| `GPT/18_사고_파괴_실패사례_조사/failure-case-research/SKILL.md` | 109 | 13449 | `955a08f83fcf38fe267dfdd11421ec5ee4e75ef45c63274aa6d65113efe97f36` |
| `GPT/13_법령_규정_행정지침_조사/law-regulation-research/SKILL.md` | 110 | 13345 | `2cac984d497476f46b61256f5d05b2cd2e37a4ce6624078458f08ebb1f561ddb` |
| `GPT/04_다국어_전문자료_검색/multilingual-research/SKILL.md` | 109 | 13623 | `a5f0f890ace51d0054f1205e71047b7b01a76a7263e34426145968c787ee7c9a` |
| `GPT/19_PDF_표_수식_도면_자료추출/pdf-technical-data-extraction/SKILL.md` | 109 | 13859 | `e5dc73dc0f33dc424449c313998f3ffb3d5b0dc5f7c96c2b9e7d2cf99bf88912` |
| `GPT/06_원본_자료_확보/primary-source-retrieval/SKILL.md` | 109 | 13529 | `1f6d1edf997cbe672423730c91cb98679bda676c7fd9d923733da2f145cdaaac` |
| `GPT/16_제조사_제품_재료_제원_조사/product-specification-research/SKILL.md` | 110 | 13510 | `ce56c1e0202e91ee8c868fef7a3d23c0f7e3178d1cdcc8a3f9e9291f363456d8` |
| `GPT/09_참고문헌_후속연구_추적/reference-chain-research/SKILL.md` | 109 | 13282 | `bcaf63bc36230b098b0b87cb9b1e3c83898d69e9c639db06b685bf6ea8bcd323` |
| `GPT/20_다중자료_교차검증/research-cross-validation/SKILL.md` | 109 | 13382 | `1bcd46dd8be0cb5e3f876dbf3ede0343dd416422a28a2f6c5a38478e13a54a90` |
| `GPT/23_원본자료_검색이력_관리/research-data-management/SKILL.md` | 111 | 13821 | `dd0b9caf2539e22a297100cc05c45017fc052c26c69d542619d18cd0414e54fc` |
| `GPT/24_최종_조사보고서_종합검수/research-final-audit/SKILL.md` | 110 | 13890 | `6a1a0d22ce8a56c0a0e7485fb858baa4b900d4373126de2ca24fe2f5aef88d9b` |
| `GPT/22_환각_허위출처_방지/research-hallucination-prevention/SKILL.md` | 111 | 13702 | `f2138bb28810aa32fbda9c5da68daa1fb8913f20c6ac6ae9984480c44fea4576` |
| `GPT/03_검색어_생성_확장/research-query-generation/SKILL.md` | 109 | 13511 | `fc94c619d907ec171a9a4a9b52ff28a64fea487660ee0756004807b51feb9b07` |
| `GPT/02_조사범위_요구사항_분석/research-scope-analysis/SKILL.md` | 110 | 13484 | `c1d47a411471c1d9da093d1e9d9cdd8a2be2ac9709c113a2a7f89eb0b2fd9bc0` |
| `GPT/07_출처_신뢰성_적용성_검증/source-credibility-check/SKILL.md` | 109 | 13545 | `caf0862ca23566c1b1f46a3498dd2751afaff70294565ea2936f1a41d5d52793` |
| `GPT/11_구조공학_전문자료_조사/structural-engineering-research/SKILL.md` | 109 | 13635 | `3685713c22a670d409f4540ff45b4c479368b7a0c41575c4c5c9220596f4c92c` |

## 한글 분류 폴더 재구성 검증

기존 SKILL.md의 바이트와 SHA-256은 변경하지 않았다. 영문 ID 폴더와 name의 일치를 유지하고 바깥에 번호와 한글 기능명을 추가했다. 이 작업은 파일 구조 검증이며 실제 플랫폼 설치·실행 검증은 아니다.
