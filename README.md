# 올팍 바람지도

2026년도 한국체육산업개발 공공데이터 활용 경진대회 출품작의 소스 코드임.
기상청 단기예보와 올림픽공원 공연 일정을 결합해, 공연 소음과 발전차 배출가스(NO₂)가
공원과 주변 1 km에 어떻게 퍼질지 72시간 앞서 강·중·약 3단계 지도로 예측함.
별도 서버나 센서 없이, 공개 데이터와 이용자 브라우저의 계산만으로 동작함.

## 서비스 화면

| 화면 | 주소 | 용도 |
| --- | --- | --- |
| 시민 화면 | <https://d0didd0ne.github.io/olpark.windmap/citizen.html> | 72시간 예측 지도, 문장 예측, 공연 일정 |
| 기관 관리 화면 | <https://d0didd0ne.github.io/olpark.windmap/station.html> | 공연·발전차 입력, 영향 강습 목록, 72시간 예측 CSV |
| 사례 재현 화면 | <https://d0didd0ne.github.io/olpark.windmap/case.html> | 2024-10-12 실제 관측 기상으로 당일 공연 소음 재계산 |

## 폴더 구조

| 경로 | 내용 |
| --- | --- |
| `citizen.html` · `station.html` · `case.html` | 서비스 화면 3개 (각각 `app/citizen.js` · `app/station.js` · `app/case.js`) |
| `app/` | 화면 코드. `shared.js`에 세 화면이 함께 쓰는 지도·데이터 로딩을 모아, 모든 화면이 같은 계산 엔진을 씀 |
| `engine/` | 계산 엔진. `noise.js` 소음(CONCAWE 4/81), `plume_v2.js` 배출가스(ISC3 가우시안 플룸), `weather.js` · `events.js` 기상·공연 일정 처리 |
| `data/` | 좌표·가정값(`assumptions.json`)과 매시 자동 갱신되는 기상·공연 데이터 |
| `scripts/` | 데이터 자동 수집 스크립트(Node.js)와 강좌정보·3D 데이터 가공 스크립트 |
| `.github/workflows/` | 매시 50분 기상·공연 데이터 자동 갱신(GitHub Actions) |
| `validation/` | 검증 기록: 구현 검증(CONCAWE 원문·Turner 워크북 예제 대조), 민감도 분석, 사례 재현(2024-06-15, 2024-10-12) |
| `docs/` | 계산 공식·가정값·민원·좌표의 출처를 정리한 근거 문서 |

검증 결과 요약: [`validation/README.md`](validation/README.md)

## 로컬 실행 방법

```
python3 scripts/dev-server.py
```

브라우저에서 `http://localhost:8787/citizen.html` 접속. 데이터를 불러오는 방식상
파일을 직접 열지 않고 위 서버를 통해 열어야 함.

검증 스크립트는 Node.js로 실행함. 예: `node validation/plume_turner_test.mjs`

## 참고

- 인증키는 코드에 없고, 자동 갱신 환경의 비밀 변수(GitHub Secrets)에만 보관함.
- 서비스는 운영 저장소에서 매시 자동 갱신되며, 이 저장소는 제출 시점(2026-12-01)의 코드를 담은 사본임.
