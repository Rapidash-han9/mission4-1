# KNFL 앱 UI 디자인 시안

> 세미나 A · AI 기반 UI/UX 디자인 시안 제작 · 장한규 (엠버_워터 조)

직접 만들고 있는 KNFL(대한미식축구협회 사회인연맹) 경기 일정·결과·순위 앱의 화면 3개를 AI 이미지 생성으로 만들고, Figma에서 후가공한 뒤 클릭해서 넘어가는 프로토타입으로 연결했습니다.

## 화면

| 화면1 · 경기일정 (메인) | 화면2 · 순위표 (목록) | 화면3 · 경기 상세 (상세) |
|:-:|:-:|:-:|
| <img src="ui/화면1_메인.png" width="220"> | <img src="ui/화면2_목록.png" width="220"> | <img src="ui/화면3_상세.png" width="220"> |

- 화면 비율: 모바일 9:16 (941×1672)

## Figma

- 디자인 (보기): https://www.figma.com/design/kwlvJei8qFH4jgiLXlVtH8/KNFL-%EC%95%B1-%EC%8B%9C%EC%95%88?node-id=0-1&t=AFMkPiCiGfjSRHc1-1
- 프로토타입 (클릭해 보기): https://www.figma.com/proto/kwlvJei8qFH4jgiLXlVtH8/KNFL-%EC%95%B1-%EC%8B%9C%EC%95%88?node-id=1-7&t=BGieG48lgEUoogAy-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A5

프로토타입에서 눌러 볼 수 있는 곳: 화면1 맨 아래 카드의 "상세" · 하단 "순위" / "일정" 탭 · 화면3의 "‹ 뒤로"

## 사용한 도구

| 용도 | 도구 |
|---|---|
| UI 화면 이미지 생성 | ChatGPT 이미지 생성 |
| 후가공 (글자 덮어쓰기), 화면 배치, Hotspot 프로토타입 | Figma |
| 보너스: 시안 이미지를 HTML/CSS 코드로 변환 | ChatGPT |

## 보너스 · 코드 변환

시안 3장을 HTML/CSS로 바꾼 파일이 `bonus/` 폴더에 있습니다. 세 파일을 같은 폴더에 받아 `index.html`을 열면 Figma 프로토타입과 같은 흐름으로 눌러서 넘어갈 수 있습니다. 자세한 과정은 작업로그 13장에 있습니다.

## 레퍼런스 출처

- 직접 만들고 있는 knfl-app 화면 캡처만 레퍼런스로 썼습니다 (`레퍼런스/` 폴더). 다른 사람의 디자인은 쓰지 않았습니다.
- 경기 일정·결과·순위 데이터는 대한미식축구협회 2026 사회인연맹리그 기록을 정리한 것입니다.
- 실제 팀 로고와 협회 로고는 사용 허락을 받지 않아서 시안에 넣지 않았습니다.

## 폴더 구조

```
.
├── README.md            이 문서 (Figma 링크, 사용한 도구)
├── 작업로그.md           프롬프트 초안 → 수정 → 최종, 바꾼 이유와 결과
├── 코랩세션리포트.md      코랩 세션 질문지
├── ui/                  최종 화면 이미지 3장
│   ├── 화면1_메인.png
│   ├── 화면2_목록.png
│   └── 화면3_상세.png
├── figma/               화면 흐름과 Hotspot 캡처
│   ├── 화면흐름_Hotspot_1메인기준.png
│   ├── 화면흐름_Hotspot_2목록기준.png
│   └── 화면흐름_Hotspot_3상세기준.png
├── bonus/               보너스: HTML/CSS 코드 변환
│   ├── index.html       화면1 (최종)
│   ├── index_v1.html    화면1 수정 전
│   ├── standings.html   화면2
│   ├── detail.html      화면3
│   └── 캡처_*.png        브라우저 결과 캡처
├── 작업과정/             버전별 이미지 (v1 초안은 로고를 가림)
└── 레퍼런스/             레퍼런스로 쓴 내 앱 캡처
```
