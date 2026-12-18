# shortform-clip — 영상 시나리오 (숏폼·클립 단위)

긴 이야기의 비트 구조(beat-structure)를 생성 모델이 실제로 만들 수 있는
클립 단위로 내리는 양식이다. 단위는 장면이 아니라 클립이다.
클립 하나 = 행동 하나, 장소 하나, 감정 변화 하나.

## 훅 (첫 3초)

플랫폼 공식 안내가 공통으로 가리키는 구간이다. Instagram은 첫 3초 안에
compelling hook을 넣고 3초 이후 시청 지속 비율을 보라고 안내하고,
TikTok Creator Academy는 구조를 Hook → Hold → Act 세 가지 일로 나눈다.
수치 벤치마크(유지율 % 등)는 출처마다 달라 확정값으로 쓰지 않는다.

훅이 3초 안에 해야 할 일 셋:
1. 호기심: 닫고 싶은 열린 고리. 답 없는 질문, 예상 밖 이미지.
2. 자기 관련성: 누구를 위한 영상인지 즉시 신호.
3. 약속: 끝까지 보면 무엇을 알거나 느끼는지 명시.

훅 유형 (하나만 골라 선언한다. 섞으면 흐려진다):
- curiosity_gap: 결과를 먼저 보여주고 과정은 숨긴다.
- pattern_interrupt: 예상과 다른 첫 프레임·소리.
- bold_claim: 검증 가능한 강한 주장. 과장하면 이탈로 돌아온다.
- relatable_pain: 대상이 이미 겪는 불편을 첫 문장으로.
- visual_shock: 스케일·변신·충돌 같은 시각 사건을 앞에.

무음 테스트: 소리 끄고 첫 3초만 본다. 무슨 영상인지 모르면 훅 실패다.
자막·화면 텍스트는 훅의 일부로 선언한다.

## 클립 단위 비트

길이별 기본 골격. 비율이지 공식이 아니다.

### 15초 (클립 2-3개)
- 0-3s 훅: 사건 또는 질문 제시.
- 3-10s 전개: 한 번의 시도와 저항.
- 10-15s 보상+루프: 답을 주고 첫 프레임으로 이어지게 끝낸다.

### 30초 (클립 3-5개)
- 0-3s 훅
- 3-8s 설립: 누가, 무엇을 원하는지 한 줄.
- 8-20s 상승: 시도 → 실패/악화. 비트마다 상태가 바뀐다.
- 20-27s 절정: 가장 큰 변화 한 번.
- 27-30s 보상: 약속 이행. 루프 또는 다음 편 고리.

### 60초 (클립 6-10개)
- 0-3s 훅, 3-10s 설립, 10-25s 상승 1, 25-35s 중간 반전,
  35-50s 상승 2, 50-57s 절정, 57-60s 보상.
- 15초·30초 지점이 이탈 체크포인트다. 그 지점 직전에
  새 정보나 판돈 상승을 배치한다.

각 비트는 beat-structure와 같은 규칙을 따른다:
change가 비면 비트가 아니라 장면이다. 합치거나 지운다.

## 클립 분할 기준

생성 모델 클립은 대체로 5-10초 단위이고, 약 10초가 품질과
지시 이행의 균형점으로 안내된다. 길게 한 번에 만들면
컷이 빠지거나 사건 순서가 바뀌는 쪽으로 무너진다.

다음 중 하나라도 해당하면 클립을 나눈다:
- 행동이 둘 이상이다 (예: 앞치마 매고, 카운터로 가고, 인사한다 = 3클립).
- 장소가 바뀐다.
- 감정 방향이 바뀐다 (emotion_in → emotion_out 부호 전환).
- 카메라 무브가 끝난다 (무브 하나 = 클립 하나가 기본).
- 대사 호흡이 끊긴다. 긴 대사는 자연스러운 쉼에서 나눈다.
- 따로 재생성할 가능성이 있다. 재생성 단위 = 클립 단위.

나누지 않는 경우 (체이닝):
- 끊으면 안 되는 연속 물리 행동, 긴 카메라 이동.
- 이때만 이전 클립 마지막 프레임을 다음 클립 첫 프레임으로 잇는다.
- 연속 샷 중간에서 자르면 이음매가 튄다. 자를 거면 컷 지점에서 자른다.

샷 길이 감각: 극영화 평균 샷은 4-6초, 세로 드라마는 2-4초로 짧다.
클립 상한(8-10초)은 평균 샷보다 길다. 상한을 채우려 하지 말고
샷 단위로 먼저 나누고, 클립에 샷을 담는다. 한 샷은 약 3초 이상
유지하는 편이 생성에서 누락이 적다.

## 선언 양식

```
clip(id, beat, seconds, hook_type?, action, place,
     emotion_in, emotion_out, change, cut_reason)
```

- action: 동사 하나로 쓴다. 둘 이상이면 분할 신호.
- cut_reason: 왜 여기서 자르는지 (action_end / place_change /
  emotion_turn / camera_end / dialogue_pause / regen_unit / chain).
  이유 없는 컷은 lint 경고 대상.
- 첫 클립은 hook_type 필수. 훅 없는 숏폼은 선언 오류로 본다.
- 마지막 클립은 payoff(보상) 또는 loop(첫 프레임 연결) 중 하나 필수.

## 검수 (verdict/1 lint 후보)

- 첫 클립 hook_type 누락: error
- 클립 seconds > 10 이면서 action 둘 이상: warning (분할 권고)
- action에 접속사로 이어진 동사 3개 이상: warning
- cut_reason 누락: warning
- emotion_in == emotion_out 클립 연속 3개: warning (평탄)
- 마지막 클립 payoff·loop 둘 다 없음: warning
- 15초·30초 체크포인트 직전 비트에 change 없음: warning

## 연결점

- beat-structure: 15비트 비율을 숏폼 길이에 압축한 것이 위 골격이다.
- emotional-arc: 클립별 emotion_in/out이 valence 곡선의 표본점이다.
- affectskill: emotion_out 강도를 표정·자세·호흡으로 번역.
- directingskill: 클립 = 콘티 장부 한 줄. 샷 스케일·전환 입력.
- Choreo: 클립 안 동작 인과·연속성 판정. 체이닝 지점은
  마지막 프레임 상태와 다음 클립 첫 상태가 같은 키로 이어진다.

## 출처

- TikTok Creator Academy Hook/Hold/Act, Instagram 첫 3초 훅 안내,
  플랫폼별 수치 차이 정리: https://transcribeavideo.com/blog/tiktok-hooks
- 훅 유형 분류와 무음 테스트 (업계 분석, 수치는 확정값 아님):
  https://dev.to/bulkdl/hook-engineering-the-science-of-the-first-3-seconds-in-short-form-video-2026-2jp9
- 클립 5-10초, 샷 단위 분할, 체이닝 기준:
  https://showmaker.studio/blog/long-ai-video-scenes
- 클립 약 10초 균형점, 샷 약 3초 이상 유지, 분할 기준:
  https://dev.meta.ai/docs/skills/muse-video-2-guide.md
- 장면당 행동 하나, 대사 쉼 분할: https://www.erasio.io/blog/make-ai-video-from-multiple-scenes
