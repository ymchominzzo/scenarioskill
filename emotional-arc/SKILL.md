# emotional-arc — 감정선 설계

감정선은 시간축 위 valence(긍정-부정) 곡선이다. 비트마다 valence 입출력을
선언하면 affectskill 강도와 directingskill 샷 거리가 그 곡선을 따른다.

## 6개 기본 아크 (Reagan et al. 2016)
Project Gutenberg 소설 1,700편 이상 감정 분석에서 도출된 핵심 궤적:
1. Rags to Riches: 꾸준한 상승
2. Tragedy: 꾸준한 하강
3. Man in a Hole: 하강 후 상승
4. Icarus: 상승 후 하강
5. Cinderella: 상승-하강-상승
6. Oedipus: 하강-상승-하강
복합 서사는 이 블록들의 연속이다. 아크를 먼저 고르고 비트를 곡선 위에 얹는다.

## 설계 규칙
- 곡선은 주인공 fortune이 아니라 관객이 느끼는 valence로 그린다.
- 최저점(All Is Lost)과 최고점(Finale 직전)의 낙차가 클수록 체감 강도 상승.
  단 낙차만 크고 중간 비트가 비면 감정이 아니라 소음이 된다.
- 비트별 감정 이름+강도(0-1)를 선언하고 affectskill 신체 신호로 번역한다.
  감정 이름만 선언하면 생성 모델이 평균 표정으로 회귀한다.
- 인접 장면 valence 점프가 크면 전환 비트(반응 샷)를 끼운다.

## 선언 양식
```
arc(shape=cinderella)
beat_emotion(beat, emotion, intensity=0..1, valence=-1..1)
```

## 출처
- Reagan et al., "The emotional arcs of stories are dominated by six basic
  shapes", EPJ Data Science 5:31 (2016). arXiv:1606.07772
- https://www.technologyreview.com/2016/07/06/158961/data-mining-reveals-the-six-basic-emotional-arcs-of-storytelling/
