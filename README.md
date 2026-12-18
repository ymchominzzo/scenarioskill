# scenarioskill

시나리오 스킬 팩. 연출의 상류다. 비트 구조와 감정선을 선언 가능하게 만들어
affectskill(감정 신체화)과 directingskill(샷·전환)이 그 선을 따라 흐르게 한다.
엔진이 아니라 어휘·선언 양식이다.

순서: 시나리오 비트 → 감정선(affectskill) → 연출(directingskill) → 동작(Choreo 판정)

## 구조
- [beat-structure](beat-structure/SKILL.md): 비트 구조 (15비트, 3막, 스토리 서클)
- [emotional-arc](emotional-arc/SKILL.md): 감정선 설계 (6개 기본 아크, valence 곡선)
- [scene-ledger](scene-ledger/SKILL.md): 장면 장부 (목적·갈등·변화·감정 입출력)
- [shortform-clip](shortform-clip/SKILL.md): 영상 시나리오 (숏폼 훅, 클립 단위 비트, 클립 분할 기준)

원칙: 비트는 사건이 아니라 변화다. 각 비트마다 주인공 상태가 무엇에서
무엇으로 바뀌는지, 감정 valence가 어디서 어디로 가는지 선언한다.
한계: 구조는 진단 도구지 공식이 아니다. 좋은 이야기의 창작 판단은 사람 몫이다.

## 연결점
- affectskill: 비트별 감정·강도를 신체 신호(FACS·자세·호흡)로 번역.
- directingskill: 비트별 purpose/emphasis/rhythm이 샷 스케일·전환 결정 입력.
- Choreo: 장면 인과·표적 전환·연속성 lint 대상. 콘티 장부와 같은 키로 연결.
- 판정 결과는 공통 `verdict/1` 스키마:
  `{schema, tool, passed, lint:[{rule, ok, severity, detail, line?}], errors, warnings}`.
  severity는 SARIF 2.1.0 `error|warning|note|none`만 (`warn` 금지).

## 추적·컴파일·검수 경계 (2026-12-18 보강)

- 비트마다 `trace_id`의 `beat:<slug>`를 부여한다. 샷·DSL·프레임·검수는 같은 ID 사슬로 연결하고, 줄 번호는 연결 키가 아니다.
- 공통: `trace/1` ID(`beat:>shot:>dsl:>frame:>check:`)로 단계 연결, `line`은 힌트일 뿐이다. 재현 메타데이터에는 모델·시드와 함께 스킬 팩 커밋 해시(`skill_packs: repo@<40자리 hex>`)를 기록하고 canvaslint가 검사한다.
- 선언→프롬프트 번역은 choreo `prompt_compile` 층이 맡고, 번역 손실은 `unsupported`로 기록한다. 생성 후 검수는 framecheck 프록시(팔레트·OCR·해상도·색상 마스크 접촉/관통/대형 점유)까지이며, 못 재는 구간은 `human_review`로 표시해 사람 눈이 메운다. 검출→재생성은 자동 루프가 아니라 결정 단계다.

## License

PolyForm Noncommercial License 1.0.0. Noncommercial use only.
Commercial use is permitted only with a K-Prompt purchase receipt and prior written permission from the copyright holder.
상업 이용은 k-prompt 구매 영수증이 있고 저작권자 서면 허가를 받은 경우에만 가능하다. See [LICENSE](LICENSE).
