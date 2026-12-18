# scene-ledger — 장면 장부

장면마다 목적·갈등·변화·감정 입출력을 한 줄로 선언한다.
directingskill 콘티 장부(storyboard-ledger)와 같은 장면 키를 쓴다.

## 필드
```
scene(id, beat, purpose, conflict, change, emotion_in, emotion_out, intensity)
```
- purpose: 이 장면이 없으면 무엇이 무너지는가. 답 못 하면 삭제 후보.
- conflict: 누가/무엇이 목적을 막는가. 막는 것이 없으면 설명 장면이다.
- change: 장면 끝에서 달라진 것. 정보·관계·자원 중 하나 이상.
- emotion_in/out: affectskill 번역 입력. 같으면 정체 구간.
- intensity: directingskill 샷 스케일·카메라 거리 입력.

## 검수 (verdict/1 lint 후보)
- purpose 누락: error
- change 누락: warning (의도된 정적 장면이면 선언으로 면제)
- emotion_in == emotion_out 연속 3장면: warning (평탄)
- beat 미배정 장면: warning
- valence 곡선과 emotion_out 방향 불일치: warning

## 출처
- 비트 시트→장면 목록→초고→비트 감사 워크플로: https://filmdaft.com/save-the-cat-beat-sheet/
- 장면 목적·갈등 개요 관행: https://storygraph.online/blog/beat-sheet/
