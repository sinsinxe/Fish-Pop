# FISH POP! – 게임 기획서 v1.0

**대만식 Fish Shooting의 슈팅 쾌감과 귀여운 물고기 수집을 결합한 3D 하이브리드 캐주얼 게임**

> 문서 변환 안내: 원본 기획 내용과 수치는 유지하였다. 참고 이미지는 검색 키워드로, 화면 목업과 그래프 및 체크리스트는 Markdown 호환 표현으로 변환하였다.

> 아트 참고 키워드: cute premium 3d stylized underwater cartoon game colorful coral reef adorable tropical fish game environment / cute colorful toy bubble cannon stylized 3d game asset / adorable giant magical whale shark boss stylized 3d underwater game

| 문서 정보 | 내용 |
|---|---|
| 프로젝트명 | FISH POP! (피쉬팝!) |
| 문서 버전 | v1.0 |
| 작성일 | 2026.12.15 |
| 최종 개정일 | 2026.12.16 |
| 개발 엔진 | Unity 6 |
| 출시 플랫폼 | Android 우선 출시, 이후 iOS |
| 개발 방향 | 인디 모바일 게임 |
| 기획 상태 | 초기 기획안 (전체 생물 목록·6단계 희귀도 및 14종 MVP 정책 확정) |

# PART 01. 게임 기본 기획

## 1. 게임 개요

대만에서 즐겨하는 물고기 포획 게임인 **Fish Shooting(捕魚遊戲)**을 기반으로, 기존의 카지노풍 게임성을 제거하고 귀여운 캐릭터와 슈팅, 수집, 성장, 탐험 콘텐츠를 결합한 캐주얼 모바일 게임을 제작한다.

플레이어는 다양한 성능의 버블 대포를 활용하여 해양생물을 포획하고, 거대한 보스에 도전하며, 자신만의 아쿠아리움을 완성해 나간다.

| 구분 | 내용 |
|---|---|
| 게임명 | FISH POP! |
| 메인 장르 | Casual Arcade Shooting |
| 서브 장르 | Collection + RPG + Aquarium |
| 아트 스타일 | Cute 3D Stylized |
| 카메라 | 3D 탑다운 / 고정 카메라 |
| 화면 비율 | 가로형 16:9 기준, 다양한 해상도 대응 |
| 조작 방식 | 터치, 드래그, 자동 발사 |
| 플레이 시간 | 스테이지당 3~5분 |
| 플레이 인원 | 싱글 플레이, 추후 멀티플레이 확장 |
| 타깃 유저 | 글로벌 캐주얼 게임 이용자 |
| 비즈니스 모델 | F2P + 리워드 광고 + 인앱 결제 |

## 2. 핵심 게임 콘셉트

> 아트 참고 키워드: cute 3d underwater arcade bubble shooting fish game colorful bubbles cartoon
**SHOOTING – 슈팅**

직관적인 조작과 경쾌한 연속 포획의 재미.

> 아트 참고 키워드: cute stylized 3d tropical fish character collection game encyclopedia colorful fish
**COLLECTION – 수집**

다양한 물고기와 희귀 해양생물 도감 완성.

> 아트 참고 키워드: colorful cute stylized 3d toy cannon weapon upgrade evolution game assets
**GROWTH – 성장**

대포 강화, 신규 무기 해금, 특수 능력 성장.

> 아트 참고 키워드: beautiful cozy cute stylized 3d aquarium game coral reef decorative colorful tropical fishes
**AQUARIUM – 아쿠아리움**

포획한 물고기가 살아 움직이는 나만의 수중 공간.

> 아트 참고 키워드: giant cute stylized 3d megalodon shark boss underwater video game fantasy
**BOSS RAID – 보스 레이드**

거대한 해양생물의 등장과 화려한 포획 연출.

> 아트 참고 키워드: magical underwater fantasy ocean exploration lost underwater temple glowing coral stylized 3d game
**EXPLORATION – 탐험**

새로운 해역과 숨겨진 전설의 생물 발견.

## 3. 핵심 차별화 전략

| 구분 | 기존 대만식 Fish Shooting | FISH POP! |
|---|---|---|
| 핵심 목적 | 배당 및 재화 획득 | 포획 및 수집 |
| 그래픽 | 사실적·카지노풍 | 귀여운 3D 스타일라이즈드 |
| 포획 방식 | 확률 기반 중심 | 명중 및 체력 기반 |
| 발사체 | 총알·포탄 | 버블·마법·특수 투사체 |
| 물고기 역할 | 보상 배율의 차이 | 고유 생태 및 특수 기믹 |
| 성장 구조 | 배팅 단위 및 화력 | 장비·스킬·수집 성장 |
| 장기 콘텐츠 | 반복 포획 | 도감·아쿠아리움·해역 탐험 |
| 보스 콘텐츠 | 고배율 보상 | 패턴 공략 및 보스 수집 |
| 주요 타깃 | 성인 이용자 중심 | 폭넓은 캐주얼 이용자 |

**핵심 개발 원칙:** 기존 대만식 게임의 연속 슈팅과 화려한 보상 연출은 계승하되, 현금성 배팅이나 환전, 확률형 배당 없이 일반적인 아케이드 게임으로 제작한다.

---

# PART 02. 핵심 게임플레이

## 4. 게임 플레이 구조

```mermaid
flowchart TD
 A[해역 선택: 스테이지 및 장비 선택] --> B[물고기 슈팅 및 포획: 조준, 발사, 콤보, 특수 스킬]
 B --> C[보스 등장 및 공략: 패턴 공략, 집중 포획]
 C --> D[스테이지 결과 및 보상: 골드, 신규 물고기, 도감 등록]
 D --> E[성장 및 아쿠아리움 관리: 대포 강화, 물고기 전시, 꾸미기]
 E -->|새로운 해역 및 콘텐츠 해금| A
```

## 5. 인게임 화면 구성

**인게임 UI 콘셉트 목업 (텍스트 레이아웃)**

```text
┌──────────────────────────────────────────────────┐
│ ● 12,500          02:35              STAGE 01    │
│ COMBO × 12                                       │
│    물고기 군집       GREAT WHITE       물고기    │
│                    [보스 체력]                   │
│                     🦈                           │
│                     ○  버블                      │
│ POWER 03   AUTO     대포          ICE  NET  II   │
└──────────────────────────────────────────────────┘
```

*실제 3D 그래픽이 아닌 레이아웃 설계용.*

| 화면 영역 | UI 구성 요소 |
|---|---|
| 상단 좌측 | 보유 골드, 콤보 카운트 |
| 상단 중앙 | 남은 플레이 시간 |
| 상단 우측 | 현재 스테이지 |
| 화면 중앙 | 물고기, 보스, 투사체, 포획 이펙트 |
| 하단 중앙 | 플레이어 대포 |
| 하단 좌측 | 대포 레벨, 자동 발사 |
| 하단 우측 | 특수 스킬, 일시정지 |
| 보스 영역 | 보스 명칭, 체력 게이지 |

## 6. 기본 조작 시스템

| 조작 | 기능 |
|---|---|
| 화면 터치 | 해당 방향으로 버블 발사 |
| 화면 터치 유지 | 연속 발사 |
| 드래그 | 대포 방향 실시간 회전 |
| 물고기 터치 | 대상 조준 및 타깃 지정 |
| AUTO 버튼 | 자동 조준 및 발사 |
| 스킬 버튼 | 특수 능력 발동 |
| 대포 변경 버튼 | 장착된 무기 전환 |

조작은 한 손으로도 쉽게 플레이할 수 있도록 설계한다. 자동 발사는 편의 기능으로 제공하되, 수동 조준과 적절한 스킬 사용이 더 효율적인 결과를 만들도록 밸런스를 조정한다.

## 7. 물고기 포획 시스템

물고기에게 버블을 명중시키면 포획 게이지가 누적되고, 게이지가 최대치에 도달하면 물고기가 버블 안에 갇히면서 포획된다.

**등장 → 버블 명중 → 포획 직전 → 포획 성공 → 보상 획득**

### 포획 판정 정책

- 물고기마다 최대 포획 게이지를 설정한다.
- 무기의 성능과 명중 여부에 따라 포획 게이지가 증가한다.
- 물고기마다 이동 속도, 방어력, 특수 기믹이 다르게 적용된다.
- 화면을 벗어나기 전에 포획해야 한다.
- 포획 성공 시 골드와 도감 등록 데이터를 획득한다.
- 이미 도감에 등록된 물고기를 포획하면 성장 재화 또는 아쿠아리움 배치용 개체를 획득한다.

### 콤보 시스템

연속으로 물고기를 포획할수록 콤보가 증가하며 추가 점수와 연출 효과가 발생한다.

| 콤보 | 연출 명칭 | 연출 효과 |
|---|---|---|
| 5 Combo | NICE! | 간단한 텍스트 및 효과음 |
| 10 Combo | GREAT! | 버블 파티클 강화 |
| 20 Combo | AWESOME! | 화면 외곽 강조 |
| 30 Combo | AMAZING! | 대포 발사 이펙트 강화 |
| 50 Combo | FISH FEVER! | 피버 모드 진입 |

### 피버 모드

일정 콤보에 도달하면 짧은 시간 동안 강화 모드에 진입한다.

발사 속도 증가, 포획 범위 확대, 전용 BGM 및 화면 색상 변화 등을 적용하여 플레이의 절정 구간을 만든다.

---

# PART 03. 물고기 콘텐츠 기획

## 8. 물고기 데이터베이스

기존에 확보한 84개 해양생물 목록과 신규 대왕 복어 파생형 1개를 FISH POP!의 초기 전체 콘텐츠 마스터 리스트(85개 항목)로 활용한다. 원본 84개 분류 수량은 아래 표에 유지한다. 전체 기획 대상과 실제 제작·플레이 가능 대상을 분리하여 관리한다.

| 분류 | 목록 항목 수 |
| --- | --- |
| 소형·관상어 | 21 |
| 일반 회유·식용어 | 14 |
| 특수 기믹 어종 | 9 |
| 상어·가오리류 | 7 |
| 연체·갑각류 등 | 7 |
| 파충류·포유류 | 8 |
| 고대·환상·보스종 | 10 |
| 가상·패러디종 | 8 |

기존 생물학적 분류 외에 게임 플레이 역할, 희귀도, 서식지, 이동 패턴을 별도의 데이터로 관리한다.

### 8.1. 전체 물고기 마스터 리스트 관리 정책

- [물고기 리스트](https://docs.google.com/spreadsheets/d/1jPjmDHaXzngxd8wgDGWasUby9CU7tgX4H2AZtGh9F1A)를 전체 콘텐츠 관리의 기준으로 사용한다. 기존 84개 항목을 빠짐없이 등록하고, 신규 생물 및 파생형도 필요에 따라 추가한다.
- 전체 목록 등록은 기획 단계의 작업이며, 모든 생물의 모델링·애니메이션·AI·연출을 즉시 제작한다는 의미가 아니다.
- 1단계 재미 검증 대상은 32절에 정의된 14종(일반 8종, 특수 기믹 4종, 보스 2종)으로 한정한다. 대왕 복어처럼 원본 모델을 공유하는 파생형도 별도 Fish ID로 관리하며, 마스터 리스트에 없으면 추가한다.
- MVP 대상 이외의 생물도 기본 속성과 콘텐츠 역할을 정의하고 미개발 상태로 관리한다. 세부 밸런스 수치는 실제 검증 이후 확정한다.
- MVP 검증이 완료되기 전에는 나머지 생물의 본 제작을 시작하지 않으며, 이후 버전별 목표와 검증 결과에 따라 개발 우선순위를 확정한다.

| 관리 항목 | 정의 |
| --- | --- |
| Fish ID | 생물별 고유 식별자. 이름 변경 및 파생형과 구분 가능 |
| 이름·분류 | 기존 목록의 이름 및 분류 유지 |
| 게임 속성 | 희귀도, 서식지, 역할, 크기, 이동 속도·패턴, 포획 요구량, 특수 기믹 |
| MVP 대상 | Yes / No. 32절의 14종만 Yes |
| 개발 단계 | MVP / Alpha / Beta / Release / Update / 미정 |
| 개발 상태 | 미개발 / 개발 중 / 개발 완료 |
| 검증 상태 | 미검증 / 검증 중 / 검증 완료 |

마스터 리스트는 전체 생물의 기획 및 제작 현황을 관리하는 자료이며, 실제 게임 등장 목록은 해당 버전에서 제작·검증하고 활성화한 생물만 포함한다. 기존 84개는 원본 목록 기준 수량이며, 대왕 복어를 추가한 현재 마스터 리스트는 85개 항목이다. 복수 생물 항목은 임시 그룹으로 관리하며 개별 분리 및 신규 생물 추가 시 총수를 갱신한다.

## 9. 물고기 희귀도 시스템

### 9.1. 등급 및 시각 디자인 공통 정책

| 등급 번호 | 영문 코드 | 한글 | 별 | 대표 컬러 (HEX) | 전체 항목 수 | MVP 수 | 게임 내 역할 |
| ---: | --- | --- | --- | --- | ---: | ---: | --- |
| 1 | COMMON | 일반 | ★ | `#9CA3AF` | 10 | 4 | 기본 포획 및 콤보 형성 |
| 2 | UNCOMMON | 고급 | ★★ | `#22C55E` | 19 | 3 | 일반보다 높은 포획 및 수집 가치 |
| 3 | RARE | 희귀 | ★★★ | `#3B82F6` | 21 | 5 | 특수 이동 및 방어 기믹 |
| 4 | EPIC | 영웅 | ★★★★ | `#A855F7` | 21 | 1 | 고난도 포획 및 엘리트 생물 |
| 5 | LEGENDARY | 전설 | ★★★★★ | `#F59E0B` | 10 | 1 | 강력한 대형 생물 및 보스 |
| 6 | MYTHIC | 신화 | ★★★★★★ | `#EF4444` | 4 | 0 | 최상위 환상종 및 레이드 보스 |
| 합계 | | | | | 85 | 14 | |

희귀도는 자연계의 실제 희귀성이 아니라 FISH POP!의 등장 빈도, 포획 난이도, 보상 및 수집 가치를 기준으로 설정한다. 등급별 컬러·별·명칭을 인게임 UI, 도감, 포획 이펙트 및 보상 연출의 공통 기준으로 사용한다. 희귀도와 플레이 유형(일반형, 군집형, 고속 이동형, 방어형, 교란형, 엘리트형, 보스형)은 별도 속성으로 관리하며, 보스 여부 자체가 특정 등급을 강제하지 않는다. 위 항목 수는 콘텐츠 구성 비율이며 인게임 등장 확률이 아니다. 실제 현금 구매와 연계된 무작위 배당 방식은 적용하지 않는다.

### 9.2. 전체 물고기 등급별 분류 (초기 마스터 리스트 기준)

| 등급 | 초기 Fish ID 구간 | 항목 수 |
| --- | --- | ---: |
| 1 일반 COMMON | `F001~F010` | 10 |
| 2 고급 UNCOMMON | `F011~F029` | 19 |
| 3 희귀 RARE | `F030~F050` | 21 |
| 4 영웅 EPIC | `F051~F071` | 21 |
| 5 전설 LEGENDARY | `F072~F081` | 10 |
| 6 신화 MYTHIC | `F082~F085` | 4 |

초기 ID 배정 구간은 85개 항목 기준이다. 이후 추가되는 생물은 미사용 ID를 부여한다. 등급 변경 후에도 기존 ID는 유지한다.

기존 84개 원본 목록 항목에 대왕 복어를 신규 파생형으로 추가하여 총 85개 항목을 등록한다. 원본 번호와 이전 Fish ID는 스프레드시트에 별도로 보존하며, 초기 Fish ID는 희귀도 오름차순 및 동일 등급 내 원본 번호 오름차순으로 F001~F085를 연속 부여한다. 대왕 복어(F071)는 복어(F040) 모델을 공유하되 별도 Fish ID를 사용한다. 이후 신규 등록 또는 등급 변경으로 인해 이미 발급된 Fish ID를 재부여하지 않는다. 복수 생물 항목 9개는 임시 그룹 ID로 관리하며, 개별 생물 확정 시 고유 ID를 새로 부여하고 등급·수량을 갱신한다. 원문 특징에 적힌 등급은 참고용이며 아래 FISH POP! 등급을 우선한다.

### ★ 일반 (COMMON) — 10개 항목

- `F001` 흰동가리 **[MVP]**
- `F002` 금붕어 **[MVP]**
- `F003` 구피 **[MVP]**
- `F004` 정어리 떼 **[MVP]**
- `F005` 열대어 (군집)
- `F006` 넙치
- `F007` 실버피쉬
- `F008` 도미
- `F009` 송어
- `F010` 불가사리

### ★★ 고급 (UNCOMMON) — 19개 항목

- `F011` 블루 탱 **[MVP]**
- `F012` 나비고기 **[MVP]**
- `F013` 불꽃 엔젤피쉬
- `F014` 로열 그라마
- `F015` 깃대돔
- `F016` 실버 무니
- `F017` 비단잉어
- `F018` 베타 (하프문·크라운테일)
- `F019` 꼬치고기
- `F020` 만새기
- `F021` 블롭피쉬
- `F022` 고등어 **[MVP]**
- `F023` 폴립테루스
- `F024` 피라냐
- `F025` 가오리 (노랑가오리)
- `F026` 핀 피쉬 / 셔틀콕 피쉬 (분리 필요)
- `F027` 블루백 연어 / 그린 파이크 (분리 필요)
- `F028` 그린길 배스 / 루비스케일 배스 (분리 필요)
- `F029` 매직 카프 / 버블 피쉬 / 로켓 피쉬 (분리 필요)

### ★★★ 희귀 (RARE) — 21개 항목

- `F030` 황제 엔젤피쉬
- `F031` 블루 다이아몬드 디스커스
- `F032` 아킬레스 탱
- `F033` 얼룩말 플레코
- `F034` 사수어
- `F035` 앵무고기
- `F036` 은아로와나
- `F037` 해마
- `F038` 참치 (참다랑어) **[MVP]**
- `F039` 날치 **[MVP]**
- `F040` 복어 **[MVP]**
- `F041` 가시고기
- `F042` 쏠배감펭
- `F043` 심해 이빨고기
- `F044` 초롱아귀
- `F045` 해파리 **[MVP]**
- `F046` 문어 **[MVP]**
- `F047` 오징어
- `F048` 바다거북
- `F049` 보석 물고기
- `F050` 공작고기 / 에일리언 피쉬 (분리 필요)

### ★★★★ 영웅 (EPIC) — 21개 항목

- `F051` 나폴레옹 피쉬
- `F052` 홍룡 (레드 아로와나)
- `F053` 개복치
- `F054` 돛새치
- `F055` 청새치
- `F056` 황새치
- `F057` 귀상어
- `F058` 고래상어
- `F059` 쥐가오리 (만타)
- `F060` 거대 가오리
- `F061` 톱가오리
- `F062` 덤보문어
- `F063` 대왕 새우·거북·불가사리 (분리 필요)
- `F064` 장수거북
- `F065` 돌고래
- `F066` 귀신고래
- `F067` 듀공
- `F068` 매너티
- `F069` 구슬강아지 / 유니코니 (분리 필요)
- `F070` 히보두스 / 틴셀피쉬 / 스켈레톤 피쉬 (분리 필요)
- `F071` 대왕 복어 **[MVP]**

### ★★★★★ 전설 (LEGENDARY) — 10개 항목

- `F072` 백상아리 **[MVP]**
- `F073` 대왕오징어
- `F074` 범고래
- `F075` 향유고래
- `F076` 메갈로돈
- `F077` 둔클레오스테우스
- `F078` 크로노사우루스
- `F079` 헬리코프리온
- `F080` 켐피 배스
- `F081` 햄모스 / 왘 / 소드 웨일 (분리 필요)

### ★★★★★★ 신화 (MYTHIC) — 4개 항목

- `F082` 리바이어던
- `F083` 산호고래
- `F084` 별고래
- `F085` 구미호 물고기

### 9.3. MVP 14종 등급 구성

| 등급 | MVP 대상 | 수량 |
| --- | --- | ---: |
| ★ 일반 | 흰동가리, 금붕어, 구피, 정어리 떼 | 4 |
| ★★ 고급 | 블루 탱, 나비고기, 고등어 | 3 |
| ★★★ 희귀 | 참치 (참다랑어), 날치, 복어, 해파리, 문어 | 5 |
| ★★★★ 영웅 | 대왕 복어 (보스) | 1 |
| ★★★★★ 전설 | 백상아리 (보스) | 1 |
| ★★★★★★ 신화 | 추후 개발 | 0 |
| 합계 | 일반·특수 12종 및 보스 2종 | 14 |

대왕 복어는 EPIC, 백상아리는 LEGENDARY로 정의한다. MYTHIC은 MVP에서 제외한다. MVP 대상과 기존 개발 범위 자체는 32절 기준을 유지한다.

### 9.4. 구글 스프레드시트 운영 정책

[물고기 리스트](https://docs.google.com/spreadsheets/d/1jPjmDHaXzngxd8wgDGWasUby9CU7tgX4H2AZtGh9F1A/edit#gid=164574876)는 다음 다섯 탭으로 관리한다.

| 탭 | 관리 목적 |
| --- | --- |
| 01. 전체 물고기 리스트 | 유일한 편집 원본. 기존 번호·분류·생물명·영문명·특징, Fish ID, 등급, 플레이 유형, MVP 체크박스, 개발 단계·상태, 검증 상태, 모델링·애니메이션·연출, 항목 분리 상태, 기획 비고 및 이전 Fish ID(참고용) 관리 |
| 02. 등급별 물고기 리스트 | 마스터 목록에서 등급 번호, 동일 등급 내 원본 번호 오름차순 자동 정렬 |
| 03. MVP 물고기 리스트 | 마스터 목록에서 MVP 체크된 대상만 자동 추출 |
| 04. 등급 설정 | 6개 등급 코드·별·컬러·의미 및 전체/MVP 항목 수 검증 |
| 05. 개발 현황 | 마스터 목록의 제작·검증 상태를 자동 조회 |

- 02·03·05번은 수식 연동 조회용이며 원본 데이터 수정은 01번에서 수행한다.
- 등급 선택값은 `1 일반 COMMON` ~ `6 신화 MYTHIC` 형식으로 통일하고, 드롭다운과 조건부 서식으로 입력값 및 시각 표현을 일관되게 관리한다.
- 확정되지 않은 플레이 유형 및 MVP 이후 제작 단계는 미정으로 유지하고 실제 개발 전 확정한다.
- 한 행에 여러 생물이 묶여 있는 항목은 개별 콘텐츠 제작 전에 1개 생물당 1행으로 정리한다. 가상·패러디 명칭은 원문 참고로만 유지하며 특정 게임 고유 명칭·디자인을 복제하지 않고 독자적인 IP로 재설계한다.
- 등급 정책 변경 시 기획서와 스프레드시트의 등급 설정, 조건부 서식, 마스터 리스트를 함께 갱신한다.

## 10. 물고기 유형별 기믹

> 아트 참고 키워드: cute adorable 3d stylized clownfish school colorful orange white fish game characters

**TYPE A. 일반형**

흰동가리, 금붕어, 블루 탱, 구피

기본 이동 패턴을 가지며 쉽게 포획할 수 있다. 초반 플레이 및 콤보 형성에 사용한다.

> 아트 참고 키워드: cute 3d cartoon school of sardine fish swimming together stylized game asset

**TYPE B. 군집형**

정어리, 고등어, 열대어

여러 마리가 군집을 형성하여 이동한다. 범위 무기와 연속 포획에 적합하다.

> 아트 참고 키워드: cute stylized 3d marlin swordfish fast swimming cartoon game character blue

**TYPE C. 고속 이동형**

참치, 날치, 청새치, 황새치

빠른 속도와 급격한 방향 전환으로 플레이어의 조준 능력을 요구한다.

> 아트 참고 키워드: cute round inflated pufferfish stylized 3d cartoon game character orange yellow

**TYPE D. 방어형**

복어, 가시복, 바다거북

일정 시간 방어막이 생성되거나 특정 부위의 명중 효과가 감소한다.

> 아트 참고 키워드: adorable purple octopus big eyes ink cloud cute stylized 3d underwater game character

**TYPE E. 교란형**

문어, 오징어, 해파리

먹물, 순간 이동, 대포 감속 등 특수 행동으로 플레이를 방해한다.

> 아트 참고 키워드: cute giant hammerhead shark stylized 3d cartoon underwater game character

**TYPE F. 엘리트형**

귀상어, 쥐가오리, 고래상어

높은 포획 게이지와 특수 이동 패턴을 보유한다. 전용 포획 연출이 적용된다.

> 아트 참고 키워드: epic adorable glowing celestial whale fantasy stylized 3d underwater boss character

**TYPE G. 보스형**

백상아리, 메갈로돈, 리바이어던, 별고래

다단계 패턴과 전용 등장·포획·결과 연출을 보유한다.

## 11. 물고기 이동 패턴 시스템

모든 물고기를 개별 스크립트로 구현하지 않고, 공통 이동 패턴 모듈을 조합하여 제작 효율을 극대화한다.

**기본 이동 패턴:** 직선 이동, 웨이브 이동, 지그재그 이동, 원형 이동, 8자형 이동, 급가속 이동.

추가적으로 군집 이동, 나선형 이동, 회피 이동, 정지 후 이동, 보스 전용 스플라인 이동을 확장할 수 있도록 설계한다.

---

# PART 04. 무기 및 성장 시스템

## 12. 대포 무기 시스템

> 아트 참고 키워드: cute blue single barrel toy bubble cannon stylized 3d game weapon isolated
**버블 캐논**
기본 단일 발사

> 아트 참고 키워드: cute orange triple barrel toy turret cannon stylized 3d cartoon game weapon isolated
**트리플 캐논**
3방향 동시 발사

> 아트 참고 키워드: cute turquoise futuristic laser cannon toy stylized 3d game turret isolated
**레이저 캐논**
직선 관통 발사

> 아트 참고 키워드: cute colorful fishing net launcher turret stylized 3d game weapon
**넷 캐논**
범위 포획

> 아트 참고 키워드: cute ice crystal frozen cannon turret blue stylized 3d cartoon game weapon
**아이스 캐논**
이동 속도 감소

> 아트 참고 키워드: cute yellow purple tesla electricity cannon turret stylized 3d cartoon game weapon
**썬더 캐논**
연쇄 명중 효과

### 대포별 성능 차별화

| 무기 | 포획력 | 발사 속도 | 범위 | 특수 능력 |
|---|---|---|---|---|
| 버블 캐논 | 중 | 중 | 단일 | 기본 포획 |
| 트리플 캐논 | 중 | 중 | 다중 | 3방향 발사 |
| 레이저 캐논 | 상 | 하 | 직선 | 관통 |
| 넷 캐논 | 중 | 하 | 광역 | 군집 포획 |
| 아이스 캐논 | 하 | 중 | 중 | 감속 |
| 썬더 캐논 | 상 | 중 | 연쇄 | 인접 대상 연쇄 명중 |

## 13. 대포 성장 시스템

> 아트 참고 키워드: cute simple wooden blue toy bubble cannon stylized 3d game asset / cute upgraded gold blue toy cannon fantasy stylized 3d game asset / epic legendary golden magical crystal bubble cannon turret stylized 3d game asset

| 성장 단계 | 성장 내용 |
|---|---|
| Lv.1~10 | 기본 포획력 증가 |
| Lv.11~20 | 발사 속도 및 이펙트 강화 |
| Lv.21~30 | 투사체 크기 및 범위 증가 |
| Lv.31~40 | 무기별 특수 능력 강화 |
| Lv.41~50 | 최종 외형 진화 및 고유 효과 |

무기는 골드와 강화 재료를 통해 확정적으로 성장시킨다. 강화 실패로 인한 장비 파괴는 적용하지 않는다.

### 무기 공통 스탯

포획력(Power), 발사 속도(Fire Rate), 투사체 속도(Projectile Speed), 범위(Range), 특수 효과(Special Effect), 스킬 쿨타임(Cooldown)을 공통 데이터로 관리한다.

## 14. 특수 스킬 시스템

| 스킬 | 기능 | 추천 상황 |
|---|---|---|
| 프리즈 | 일정 시간 물고기 감속 | 고속 이동 물고기 |
| 메가 버블 | 대형 범위 포획 | 군집 물고기 |
| 썬더 체인 | 주변 물고기 연쇄 명중 | 밀집 구간 |
| 블랙홀 | 주변 물고기를 중앙으로 흡인 | 콤보 형성 |
| 타임 스톱 | 짧은 시간 물고기 이동 정지 | 희귀 물고기 |
| 슈퍼 캐논 | 일정 시간 포획력 증가 | 대형 보스 |
| 버블 레인 | 화면 전체에 버블 생성 | 대규모 물고기 등장 |
| 골든 피버 | 일정 시간 골드 획득량 증가 | 보상 집중 구간 |

스킬은 플레이를 통해 충전하거나 쿨타임이 완료되면 사용할 수 있도록 설계한다.

---

# PART 05. 해역 및 스테이지 기획

## 15. 월드 구성

> 아트 참고 키워드: beautiful colorful tropical coral reef underwater cute stylized 3d game environment bright sun rays

WORLD 01 · 입문

**CORAL PARADISE – 산호초 낙원**

밝고 아름다운 열대 산호초 지역.

주요 생물: 흰동가리, 블루 탱, 나비고기, 복어

보스: 대왕 복어

> 아트 참고 키워드: cute stylized 3d freshwater underwater lake aquatic plants lily roots peaceful sunlight game environment

WORLD 02 · 초급

**FRESHWATER GARDEN – 민물 정원**

수초와 바위가 가득한 담수 지역.

주요 생물: 금붕어, 구피, 비단잉어, 피라냐

보스: 황금 비단잉어

> 아트 참고 키워드: stylized 3d underwater shipwreck treasure chest coral cartoon adventure game environment

WORLD 03 · 중급

**SUNKEN TREASURE – 침몰선의 비밀**

보물과 고대 유물이 숨겨진 침몰선.

주요 생물: 문어, 오징어, 가오리, 바다거북

보스: 대왕문어

> 아트 참고 키워드: cute stylized 3d open blue ocean underwater sun rays schools of fish tropical game environment

WORLD 04 · 상급

**BLUE FRONTIER – 푸른 대양**

빠르게 이동하는 대형 회유 어종의 서식지.

주요 생물: 참치, 날치, 청새치, 귀상어

보스: 백상아리

> 아트 참고 키워드: beautiful mysterious bioluminescent deep sea abyss glowing jellyfish stylized 3d underwater game environment

WORLD 05 · 고급

**DEEP ABYSS – 심해의 심연**

발광 생물과 어두운 지형이 특징인 심해 지역.

주요 생물: 초롱아귀, 블롭피쉬, 덤보문어

보스: 대왕오징어

> 아트 참고 키워드: ancient prehistoric underwater ruins giant skeleton fossils stylized 3d fantasy game environment

WORLD 06 · 전문가

**ANCIENT OCEAN – 고대의 바다**

멸종한 고대 해양생물이 살아 있는 신비한 해역.

주요 생물: 헬리코프리온, 둔클레오스테우스, 크로노사우루스

보스: 메갈로돈

> 아트 참고 키워드: magical celestial fantasy underwater ocean glowing stars crystals dreamy cute stylized 3d game environment

WORLD 07 · 최상급

**FANTASY OCEAN – 환상의 바다**

현실에 존재하지 않는 신비로운 생물의 서식지.

주요 생물: 보석 물고기, 산호고래, 오리지널 환상어종

보스: 리바이어던, 별고래

## 16. 스테이지 시간 구성

기본 스테이지는 180초를 기준으로 설계하며, 해역별 난이도에 따라 조정한다.

| 시간 | 단계 | 내용 |
| --- | --- | --- |
| 0~30초 | Warm-up | 일반 물고기 등장 및 콤보 형성 |
| 30~90초 | Main Wave | 군집 및 특수 물고기 등장 |
| 90~120초 | Fever Wave | 밀집 등장으로 피버 진입 기회 제공 |
| 120~170초 | Boss Battle | 대형 보스 등장 및 패턴 공략 |
| 170~180초 | Result | 포획 결과 및 보상 정산 |

---

# PART 06. 보스 레이드 시스템

## 17. 보스 캐릭터 구성

> 아트 참고 키워드: giant adorable yellow puffer fish boss cute stylized 3d game character
**대왕 복어**
팽창 및 방어막 기믹

> 아트 참고 키워드: giant adorable golden koi fish fantasy boss stylized 3d game character gold sparkling
**황금 비단잉어**
황금 분신 및 회피 기믹

> 아트 참고 키워드: giant cute purple octopus underwater boss stylized 3d cartoon game character
**대왕문어**
다중 부위 및 먹물 기믹

> 아트 참고 키워드: giant cute great white shark smiling stylized 3d cartoon game boss
**백상아리**
고속 돌진 및 방향 전환

> 아트 참고 키워드: epic cute giant megalodon shark ancient prehistoric underwater boss stylized 3d game
**메갈로돈**
다단계 페이즈 및 약점 공략

> 아트 참고 키워드: magical giant celestial star whale galaxy glowing constellations cute stylized 3d fantasy underwater game boss
**별고래**
별빛 방어막 및 최종 레이드

## 18. 보스 연출 및 전투 구조

**WARNING**

화면 외곽 경고, 기존 BGM 페이드아웃, 주변 물고기 이동 및 화면 정리.

**BOSS INTRO**

전용 등장 애니메이션, 카메라 줌아웃, 보스 이름과 체력 게이지 표시.

**PHASE 01 – 기본 공략**

보스 기본 이동 패턴과 약점 공략.

**PHASE 02 – 강화 상태**

포획 게이지 50% 도달 시 특수 패턴, 외형 및 이펙트 변화.

**FINAL CAPTURE**

최종 명중 시 짧은 슬로모션, 대형 버블 생성, 보스 포획.

**VICTORY**

골드 및 도감 보상, 최초 포획 시 전용 캐릭터 획득 연출.

보스전은 FISH POP!의 가장 중요한 연출 콘텐츠로 설정한다. 최초 포획은 특별하게 연출하고, 반복 플레이에서는 연출을 단축하거나 스킵할 수 있도록 구현한다.

---

# PART 07. 수집 및 아쿠아리움

## 19. 물고기 도감 시스템
> 아트 참고 키워드: premium cute mobile aquarium fish collection encyclopedia game UI grid adorable 3d colorful fish characters rarity stars rounded cards

물고기 도감은 플레이어의 장기 목표를 제공하는 핵심 메타 콘텐츠다.

| 항목 | 데이터 |
|---|---|
| 물고기 이름 | 한글 및 영문 |
| 희귀도 | 1~6성 |
| 캐릭터 프리뷰 | 실시간 3D 모델 |
| 서식 해역 | 발견 가능한 지역 |
| 최초 포획일 | 최초 획득 기록 |
| 누적 포획 수 | 전체 포획 기록 |
| 특수 능력 | 물고기 고유 기믹 |
| 생물 설명 | 간단한 생태 또는 세계관 정보 |
| 수집 상태 | 미발견 / 발견 / 포획 완료 |

미발견 물고기는 실루엣으로 표시하여 호기심을 유도한다. 각 해역별 도감 완성 시 특별 장식물과 장비 스킨 등을 지급한다.

## 20. 나만의 아쿠아리움

> 아트 참고 키워드: beautiful cute 3d stylized aquarium mobile game colorful tropical fish coral rocks underwater plants cozy aquarium / magical fantasy aquarium glowing crystals cute jellyfish and whale stylized 3d game interior

포획한 물고기를 자신의 아쿠아리움에 배치하고 감상할 수 있는 힐링 콘텐츠를 제공한다.

아쿠아리움은 단순한 물고기 보관함이 아닌, 플레이어가 자신만의 수중 세계를 만들어 나가는 공간으로 발전시킨다.

| 시스템 | 기능 |
|---|---|
| 물고기 배치 | 수집한 물고기를 수조에 배치 |
| 수조 확장 | 수조 크기 및 배치 가능 수 증가 |
| 장식물 | 산호, 해초, 보물상자, 유적 등 |
| 먹이 주기 | 물고기와의 상호작용 |
| 친밀도 | 상호작용을 통한 성장 |
| 골드 생산 | 아쿠아리움 성장에 따른 재화 생산 |
| 환경 변경 | 배경, 바닥, 조명 변경 |
| 포토 모드 | UI 제거 후 화면 촬영 |
| 방문하기 | 추후 친구 아쿠아리움 방문 |

물고기 모델과 기본 애니메이션은 인게임 슈팅 콘텐츠와 공유하여 중복 제작을 최소화한다.

---

# PART 08. 아트 및 연출 기획

## 21. 아트 디렉션

**Cute Premium 3D Stylized**

귀여운 캐릭터와 고급스러운 색감, 부드러운 라이팅을 결합한 글로벌 캐주얼 스타일을 지향한다.

> 아트 참고 키워드: premium adorable 3d cartoon clownfish rounded body big expressive eyes smooth materials game character / cute premium stylized 3d blue tang fish cartoon character big eyes rounded / adorable stylized 3d shark game character rounded body smooth plastic clay material / cute premium stylized 3d octopus game character purple rounded big eyes

### 아트 제작 공통 규칙

| 항목 | 제작 방향 |
|---|---|
| 캐릭터 비율 | 머리와 몸통을 크고 둥글게 과장 |
| 눈 | 크고 명확한 형태, 하이라이트 강조 |
| 실루엣 | 작은 화면에서도 어종 구분 가능 |
| 색상 | 선명한 메인 컬러와 보조 컬러 |
| 재질 | 부드러운 플라스틱·클레이풍 재질 |
| 텍스처 | 과도한 실사 디테일 배제 |
| 표정 | 친근하고 귀여운 감정 표현 |
| 배경 | 캐릭터보다 낮은 시각적 대비 |
| 라이팅 | 부드러운 환경광 및 수중 카우스틱 |
| UI | 둥근 형태와 직관적인 아이콘 |
| VFX | 버블, 별빛, 물결, 반짝임 중심 |

## 22. 캐릭터 애니메이션 제작 규칙

| Animation | 필수 여부 | 설명 |
|---|---|---|
| Idle | 필수 | 제자리 유영 |
| Swim | 필수 | 기본 이동 |
| Fast Swim | 선택 | 급가속 및 빠른 이동 |
| Turn | 필수 | 이동 방향 전환 |
| Hit | 필수 | 버블 명중 리액션 |
| Capture | 필수 | 버블 포획 애니메이션 |
| Escape | 선택 | 화면 이탈 및 도주 |
| Special | 선택 | 어종별 특수 기믹 |
| Boss Intro | 보스 필수 | 전용 등장 연출 |
| Boss Phase | 보스 필수 | 페이즈 전환 |
| Boss Capture | 보스 필수 | 전용 포획 연출 |
| Aquarium Interaction | 선택 | 먹이 및 터치 반응 |

일반 어종은 가능한 범위에서 공용 리깅과 애니메이션을 활용한다.

## 23. 연출 디렉션

> 아트 참고 키워드: cute magical blue bubble burst sparkling water splash stylized cartoon game VFX
**버블 명중 연출**
물방울, 스케일 반응, 짧은 하이라이트

> 아트 참고 키워드: colorful cartoon game golden coins burst sparkles reward visual effects
**포획 보상 연출**
버블 팝, 코인 이동, 콤보 텍스트

> 아트 참고 키워드: colorful magical rainbow glowing underwater fever mode arcade game visual effects
**피버 연출**
화면 색상 변화, 전용 발사체 및 BGM

> 아트 참고 키워드: epic glowing magical golden underwater vortex fantasy boss capture cartoon game visual effects
**보스 포획 연출**
슬로모션, 대형 버블, 피니시 이펙트

### 연출 중요도 정책

| 등급 | 대상 | 연출 강도 |
|---|---|---|
| Tier 1 | 일반 물고기 명중 | 최소 |
| Tier 2 | 일반 물고기 포획 | 낮음 |
| Tier 3 | 희귀 물고기 포획 | 중간 |
| Tier 4 | 피버 및 엘리트 포획 | 높음 |
| Tier 5 | 보스 포획 | 매우 높음 |
| Tier 6 | 최초 신화 생물 포획 | 최고 |

모든 순간을 화려하게 표현하기보다는, 일반 포획에서부터 희귀 생물과 보스 포획까지 연출의 강도를 단계별로 높여 시각적인 쾌감과 기대감을 극대화한다.

---

# PART 09. 경제 및 수익화 시스템

## 24. 게임 재화

> 아트 참고 키워드: cute stylized 3d mobile game shiny golden coin icon isolated

**Gold – 골드**
일반 재화

물고기 포획 및 스테이지 클리어를 통해 획득. 대포 강화 및 일반 장식 구매에 사용.

> 아트 참고 키워드: cute stylized 3d mobile game turquoise blue diamond gem icon isolated

**Gem – 보석**
프리미엄 재화

업적, 이벤트, 인앱 결제를 통해 획득. 특수 스킨과 장식물 구매에 사용.

> 아트 참고 키워드: cute stylized 3d magical colorful seashell icon mobile game asset

**Shell – 조개**
아쿠아리움 재화

물고기 수집 및 아쿠아리움 콘텐츠를 통해 획득. 수조 확장과 전용 장식물에 사용.

> 아트 참고 키워드: cute stylized 3d fantasy crystal gear upgrade material mobile game icon

**Upgrade Core – 강화 코어**
장비 성장 재료

보스 및 특정 미션을 통해 획득. 대포의 상위 성장 단계 해금에 사용.

## 25. 수익화 모델

| 수익화 항목 | 적용 방식 | 우선순위 |
|---|---|---|
| 리워드 광고 | 스테이지 결과 보상 증가 | 높음 |
| 리워드 광고 | 일일 무료 재화 | 높음 |
| 스타터 패키지 | 초기 장비 및 스킨 | 중간 |
| 보석 판매 | 장식물 및 확정 상품 구매 | 중간 |
| 대포 스킨 | 외형 및 발사체 변경 | 높음 |
| 아쿠아리움 테마 | 특별 배경 및 장식 | 높음 |
| 시즌 패스 | 시즌 미션 및 보상 | 출시 이후 |
| 광고 제거 | 강제 광고가 있는 경우 제거 | 선택 |

### 수익화 원칙

기본 슈팅 플레이는 무료로 제공하며, 골드가 부족하다는 이유로 기본 대포를 발사하지 못하는 구조는 적용하지 않는다.

성장 및 수집의 편의성과 심미적 만족을 중심으로 수익화하고, 일반 유저도 꾸준히 플레이하면 모든 주요 해역과 생물을 경험할 수 있도록 설계한다.

---

# PART 10. UI/UX 및 메뉴 구조

## 26. 전체 메뉴 플로우

```mermaid
flowchart TD
 A[SPLASH / INTRO] --> B[MAIN LOBBY]
 B --> C[해역 선택] --> D[장비 선택] --> E[IN-GAME] --> F[RESULT] --> G[보상·성장] --> B
 B --> H[아쿠아리움]
 B --> I[물고기 도감]
 B --> J[장비·상점]
```

## 27. 주요 화면 구성

> 아트 참고 키워드: cute premium stylized underwater mobile casual game main lobby UI colorful fish play button landscape game screen
**메인 로비**
플레이, 장비, 도감, 아쿠아리움

> 아트 참고 키워드: cute underwater mobile casual game world map level selection islands coral ocean journey game UI
**월드 선택**
해역 및 스테이지 해금

> 아트 참고 키워드: cute cartoon underwater bubble fish shooting casual mobile game gameplay landscape screen cannon bottom
**인게임**
물고기 포획 및 보스 플레이

> 아트 참고 키워드: cute colorful mobile casual game victory result screen three stars coins adorable fish character reward UI
**결과 화면**
점수, 포획 결과, 보상

> 아트 참고 키워드: cute mobile game weapon upgrade inventory UI colorful cartoon 3d toy cannons
**장비 관리**
대포 장착 및 강화

> 아트 참고 키워드: cute premium mobile game fish collection encyclopedia UI colorful 3d fish cards aquarium game
**물고기 도감**
수집 및 희귀도 확인

---

# PART 11. 기술 개발 방향

## 28. 개발 환경

| 항목 | 권장 기술 |
|---|---|
| Game Engine | Unity 6 |
| Render Pipeline | URP |
| Programming | C# |
| 3D Modeling | Blender |
| UI | Unity UGUI |
| Animation | Animator + 공통 애니메이션 클립 |
| VFX | Particle System |
| Data Management | ScriptableObject + JSON |
| Resource Management | Addressables |
| Object Management | Object Pooling |
| Save System | Local Save → Cloud Save 확장 |
| Version Control | Git / GitHub |
| Target FPS | 60 FPS 목표, 저사양 30 FPS 대응 |

## 29. 핵심 모듈 아키텍처

```mermaid
flowchart TD
    A[Game Manager] --> B[Stage System]
    A --> C[Player System]
    A --> D[Fish System]
    A --> E[Boss System]
    A --> F[Meta System]
    B --> B1[Wave Manager]
    B --> B2[Spawn Manager]
    C --> C1[Cannon Controller]
    C --> C2[Projectile System]
    C --> C3[Skill System]
    D --> D1[Fish Controller]
    D --> D2[Movement Pattern]
    D --> D3[Capture System]
    E --> E1[Boss State Machine]
    E --> E2[Boss Pattern]
    F --> F1[Fish Collection]
    F --> F2[Aquarium]
    F --> F3[Equipment Upgrade]
    F --> F4[Save System]
```

### 데이터 기반 개발 원칙

물고기 추가 시 기존 코드를 수정하지 않고, 모델 프리팹과 설정 데이터를 등록하는 것만으로 새로운 생물이 등장할 수 있도록 설계한다.

특히 다음 요소는 공통화한다.

- FishData : Fish ID, 이름, 희귀도, 포획력 요구량, 이동 속도, 프리팹 정보, MVP 대상 및 런타임 활성화 여부.
- MovementPatternData : 이동 경로 및 행동 패턴.
- CannonData : 발사체 및 무기별 성능.
- StageData : 제한 시간, 등장 생물 및 클리어 조건.
- WaveData : 물고기 등장 시간, 수량, 군집 배치.
- BossData : 페이즈, 특수 기믹 및 연출 정보.
- RewardData : 스테이지 및 수집 보상.
- AquariumData : 수조 및 장식물 배치 정보.

**콘텐츠 활성화 규칙:** 전체 마스터 리스트와 런타임 활성 목록을 분리한다. MVP 빌드에서는 32절에 명시된 14종 중 필수 프리팹·설정이 준비되어 활성화된 생물만 스폰·웨이브·보스·도감 획득 대상에 포함한다. 미개발 또는 비활성 생물은 게임에 등장하지 않으며, 누락된 리소스를 참조하지 않도록 데이터 검증과 스폰 필터링을 적용한다. 기존 기믹 범위 내의 신규 생물은 프리팹과 공통 모듈 설정 및 데이터 등록만으로 확장하고, 신규 기믹이 필요한 경우 공통 모듈의 확장성을 유지한다.

## 30. 프로젝트 폴더 구조

```text
Assets/
└── _FishPop/
    ├── Art/
    │   ├── Characters/
    │   │   ├── Fish/
    │   │   └── Boss/
    │   ├── Weapons/
    │   ├── Environments/
    │   ├── Animations/
    │   ├── Materials/
    │   ├── Textures/
    │   ├── VFX/
    │   └── UI/
    ├── Audio/
    │   ├── BGM/
    │   └── SFX/
    ├── Scripts/
    │   ├── Core/
    │   ├── Fish/
    │   ├── Movement/
    │   ├── Combat/
    │   ├── Weapons/
    │   ├── Boss/
    │   ├── Stage/
    │   ├── Aquarium/
    │   ├── Collection/
    │   ├── Economy/
    │   ├── UI/
    │   └── Save/
    ├── Data/
    ├── Prefabs/
    ├── Scenes/
    ├── Editor/
    └── Tests/

Doc/
├── GameDesign/
├── ArtGuide/
├── TechnicalDesign/
├── DevelopmentPlan/
└── WorkHistory/
```

---

# PART 12. 1차 프로토타입 개발 계획

## 31. MVP 개발 범위

**FISH POP! Prototype v0.1**

MVP의 목적은 전체 생물을 제작하는 것이 아니라, 대표 14종을 통해 전체 생물에 공통 적용할 수 있는 슈팅의 핵심 재미(조준, 발사, 명중, 타격감, 이동 패턴, 포획, 보상 및 보스 연출)를 검증하는 것이다.

| 범위 구분 | 적용 대상 |
| --- | --- |
| 전체 콘텐츠 기획·목록 등록 | 기존 84개 생물 및 신규·파생형 전체 |
| 공통 시스템 설계 | 전체 생물의 단계적 확장을 고려 |
| 1단계 MVP 제작·플레이·재미 검증 | 대표 14종(일반·특수 12종 + 보스 2종) |
| 이후 콘텐츠 제작·활성화 | MVP 검증 결과와 버전별 로드맵에 따라 순차 적용 |

| 항목 | 목표 |
| --- | --- |
| 물고기·보스 (실제 제작 및 검증) | 14종 |
| 대포 무기 | 3종 |
| 해양 배경 | 1종 |
| 이동 패턴 | 5종 |
| 포획 이펙트 | 3종 |
| 보스 전투 | 2종 |
| 도감 시스템 | 1개 |
| 강화 시스템 | 1개 |
| 성능 목표 | 60 FPS |

## 32. 1차 제작 물고기 리스트 (MVP 14종)

개별 희귀도 및 등급별 구성은 9.3절을 따른다. MVP 보스는 대왕 복어(영웅) 및 백상아리(전설)이며 신화 등급은 추후 개발한다.

아래 14종은 전체 마스터 리스트에서 우선 제작·활성화할 검증용 대상이다. 크기, 이동 속도, 군집, 방어, 교란, 포획 난이도, 보스 패턴 및 연출 등 서로 다른 특성을 대표하도록 구성하며, 나머지 생물은 전체 목록에 유지한다.

> 아트 참고 키워드: cute stylized 3d clownfish game character isolated
**흰동가리**

> 아트 참고 키워드: cute stylized 3d blue tang fish game character isolated
**블루 탱**

> 아트 참고 키워드: cute stylized 3d goldfish game character isolated
**금붕어**

> 아트 참고 키워드: cute stylized 3d butterflyfish game character isolated
**나비고기**

> 아트 참고 키워드: cute stylized 3d sardine fish game character isolated
**정어리**

> 아트 참고 키워드: cute stylized 3d guppy fish colorful tail game character isolated
**구피**

> 아트 참고 키워드: cute stylized 3d mackerel fish game character isolated
**고등어**

> 아트 참고 키워드: cute stylized 3d tuna fish game character isolated
**참치**

> 아트 참고 키워드: cute stylized 3d pufferfish game character isolated
**복어**

> 아트 참고 키워드: cute stylized 3d flying fish game character isolated
**날치**

> 아트 참고 키워드: cute stylized 3d purple octopus game character isolated
**문어**

> 아트 참고 키워드: cute stylized 3d pink jellyfish game character isolated
**해파리**

> 아트 참고 키워드: cute giant golden pufferfish king boss stylized 3d game character isolated
**대왕 복어**

BOSS 01

> 아트 참고 키워드: cute giant great white shark boss stylized 3d cartoon game character isolated
**백상아리**

BOSS 02

일반 물고기 8종, 특수 기믹 4종, 보스 2종으로 구성한다. 대왕 복어는 기존 복어 모델을 활용한 보스 파생형으로 제작하여 리소스 비용을 절감한다.

프로토타입에서는 담수어와 해수어를 함께 사용해 기능을 검증하되, 정식 버전에서는 서식지에 맞게 분리한다.

## 33. 단계별 개발 로드맵

### 콘텐츠 정책 및 검증 게이트

| 구분 | 개발 및 검증 방향 | 기존 작업 단계와의 관계 |
| --- | --- | --- |
| 사전 설계 (Gate 0) | 전체 물고기 마스터 리스트 등록, 기본 속성 정의, MVP 14종 표시 | PHASE 01 시작 전 또는 초기 설계 |
| 1단계 재미 검증 (Gate 1) | 대표 14종 제작, 슈팅·이동·피격·포획·보상·보스 연출 검증 | PHASE 01~03 핵심 플레이 작업 및 34절 MVP 완료 기준 |
| 2단계 핵심 재미 고도화 (Gate 2) | 테스트 결과를 기반으로 조작감·시스템·밸런스·연출 개선 및 재검증 | 초기 테스트 이후 반복 개선 |
| 3단계 콘텐츠 확장 (Gate 3) | 검증된 공통 시스템으로 미개발 생물을 순차 제작·활성화 | PHASE 05 및 35절 버전별 확장 목표 |

위 게이트는 콘텐츠 범위와 재미 검증을 관리하기 위한 기준이며, 아래 기존 PHASE 01~06의 작업 단계 번호 및 예상 기간은 유지한다. PHASE 04의 기본 도감·강화 등 MVP 완료에 필요한 항목은 34절 기준에 따라 검증하며, 본격적인 콘텐츠 확장은 핵심 재미 확인과 개선 이후 진행한다.

### 세부 개발 작업 일정

| 단계 | 목표 | 작업 내용 | 예상 기간 |
| --- | --- | --- | --- |
| PHASE 01 | 핵심 슈팅 프로토타입 | 대포 조작, 발사체, 물고기 이동, 충돌 판정, 포획 | 1~2주 |
| PHASE 02 | 캐릭터 및 특수 기믹 | 물고기 12종, 이동 패턴 모듈, 특수 행동, 무기 3종 | 2~3주 |
| PHASE 03 | 보스 및 연출 시스템 | 보스 2종, 페이즈, 콤보, 피버, 포획 연출 | 2~3주 |
| PHASE 04 | 수집 및 성장 시스템 | 도감, 장비 강화, 재화, 저장, 로비 UI | 2~3주 |
| PHASE 05 | 아쿠아리움 및 콘텐츠 확장 | 수조 배치, 장식물, 해역 및 생물 추가 | 3~5주 |
| PHASE 06 | 출시 준비 | QA, 최적화, 광고, 인앱결제, 다국어, Google Play 등록 | 2~4주 |

**전체 개발 예상 범위: 12~20주**

기존 에셋 및 AI 개발 에이전트를 활용하는 소규모 개발 환경을 가정한 초기 추정치입니다. 실제 리소스 품질, 개발 인원, 작업 가능 시간에 따라 달라지며 출시 보장 일정은 아닙니다.

## 34. 프로토타입 개발 완료 기준
### MVP 완료 체크리스트

**핵심 플레이**

- [ ] 터치 및 드래그 방향으로 대포가 정상 발사된다.
- [ ] 물고기가 공통 이동 패턴에 따라 움직인다.
- [ ] 버블 명중 및 포획 판정이 정상 작동한다.
- [ ] 포획 및 콤보 보상이 정상 지급된다.

**콘텐츠**

- [ ] 전체 마스터 리스트에 기존 84개 항목을 누락 없이 등록하고 신규·파생형을 필요에 따라 추가한다.
- [ ] 고유 Fish ID, MVP 대상, 개발 단계, 개발 상태, 검증 상태를 관리한다.
- [ ] 32절의 일반·특수 물고기 12종 및 보스 2종만 MVP 대상으로 지정한다.
- [ ] 일반 및 특수 물고기 12종의 모델·애니메이션·이동·포획 기능이 정상 작동한다.
- [ ] 보스 2종의 등장과 포획이 정상 작동한다.
- [ ] 미개발·비활성 생물이 MVP 스폰·웨이브·보스·도감 획득 대상에 포함되지 않는다.
- [ ] 대포 3종의 기능 차이가 구현된다.
- [ ] 180초 스테이지를 정상 완료할 수 있다.

**기술 및 품질**

- [ ] 도감 등록 및 저장·불러오기가 정상 작동한다.
- [ ] 기존 공통 기믹 범위 내에서 프리팹 및 데이터 등록만으로 신규 물고기 추가가 가능하다.
- [ ] 오브젝트 풀링이 적용된다.
- [ ] 목표 Android 기기에서 성능을 검증한다.

**재미 검증 및 확장 승인**

- [ ] 14종을 활용한 플레이 테스트로 조작감, 명중 피드백, 포획의 타격감, 이동·기믹의 차별성, 콤보·보상 및 보스 연출의 재미를 확인한다.
- [ ] 테스트 결과와 개선 사항을 기록하고, 핵심 재미에 대한 개선·재검증을 완료한 후 후속 생물 제작 범위를 확정한다.

---

# PART 13. 정식 출시 및 장기 확장

## 35. 버전별 콘텐츠 확장 목표

각 버전의 생물 수는 마스터 리스트 총수와 별개로 해당 버전에서 실제 제작 및 활성화하는 누적 목표 수량이다. 전체 생물 목록은 초기부터 유지하고, MVP 재미 검증 후 다음 버전의 제작 대상을 선별한다.

| 개발 버전 | 제작·활성화 생물 수 (누적) | 해역 | 대포 | 주요 목표 |
|---|---:|---:|---:|---|
| v0.1 Prototype | 14종 | 1개 | 3종 | 핵심 재미 검증 |
| v0.5 Alpha | 30종 | 3개 | 4종 | 성장 및 도감 |
| v0.9 Beta | 45종 | 5개 | 6종 | 아쿠아리움 및 QA |
| v1.0 Release | 60종 | 6개 | 6종 | Google Play 출시 |
| v1.5 Update | 84종 이상 | 7개 이상 | 8종 이상 | 고대·환상 해역 |
| v2.0 Expansion | 100종 이상 | 10개 이상 | 10종 이상 | 멀티플레이 및 협동 레이드 |

## 36. 장기 확장 콘텐츠

> 아트 참고 키워드: four cute colorful toy cannons multiplayer underwater arcade fish shooting cooperative game stylized 3d

**4인 실시간 협동 모드**

대만식 물고기 게임의 다인 플레이 구조를 도입하여 한 화면에서 여러 플레이어가 함께 포획한다.

> 아트 참고 키워드: giant cute fantasy sea dragon underwater raid boss surrounded by magical bubbles stylized 3d game

**월드 보스 레이드**

여러 플레이어가 협력하여 거대한 해양 괴수를 공략한다.

> 아트 참고 키워드: cute christmas themed underwater aquarium colorful fish santa hats gifts stylized 3d game

**시즌 및 이벤트**

크리스마스, 할로윈, 설날 등 시즌별 생물과 대포 스킨, 아쿠아리움 테마를 추가한다.

> 아트 참고 키워드: beautiful cute luxurious fantasy aquarium underwater palace colorful coral fish stylized 3d game

**소셜 아쿠아리움**

친구의 아쿠아리움을 방문하고 장식 및 수집 상태를 공유한다.

## 37. 글로벌 출시 전략

초기 출시 언어는 영어, 한국어, 번체 중국어를 우선 고려한다. 특히 대만 시장에서는 친숙한 포획 슈팅 구조를 강조하고, 글로벌 시장에서는 귀여운 캐릭터와 아쿠아리움 수집 콘텐츠를 중심으로 홍보한다.

| 시장 | 주요 홍보 콘셉트 |
|---|---|
| 대만 | 친숙한 捕魚遊戲의 캐주얼 재해석 |
| 한국 | 슈팅, 성장, 도감 수집 |
| 일본 | 귀여운 캐릭터와 힐링 아쿠아리움 |
| 북미·유럽 | Arcade Shooter + Cozy Collection |
| 동남아시아 | 직관적인 슈팅 및 협동 플레이 |

출시 전 게임명 중복과 상표권, 국가별 스토어 정책, 연령 등급을 별도로 검토해야 한다.

---

# PART 14. 핵심 검증 목표 및 개발 원칙

## 38. 출시 전 KPI 목표

| 지표 | 초기 목표 |
|---|---:|
| D1 Retention | 35% 이상 |
| D7 Retention | 15% 이상 |
| D30 Retention | 5% 이상 |
| 첫 스테이지 완료율 | 85% 이상 |
| 첫 보스 포획 성공률 | 80% 이상 |
| 튜토리얼 완료율 | 90% 이상 |
| 일일 평균 플레이 시간 | 15분 이상 |
| Crash-free Users | 99.5% 이상 |
| 일반 기기 프레임 | 60 FPS 목표 |

위 수치는 실제 성과나 시장 평균이 아닌 소프트 론칭 시 검증할 내부 목표다. 테스트 결과에 따라 조정한다.

## 39. 프로젝트 핵심 개발 원칙

1. **재미 우선:** 아쿠아리움이나 상점보다 기본 슈팅의 재미를 먼저 검증한다.
2. **모듈화:** 물고기, 대포, 이동 패턴, 보스, 스테이지를 독립적으로 확장할 수 있게 설계한다.
3. **데이터 중심:** 콘텐츠 추가 시 코드 수정을 최소화한다.
4. **리소스 재사용:** 캐릭터 모델과 애니메이션을 슈팅 및 아쿠아리움에서 공유한다.
5. **연출 차별화:** 연속 포획, 피버, 보스 포획의 시청각적 쾌감을 극대화한다.
6. **모바일 최적화:** 오브젝트 풀링, 드로우콜, 텍스처 및 파티클 성능을 지속 관리한다.
7. **독자적인 IP:** 기존 게임 고유 캐릭터를 복제하지 않고 FISH POP!만의 디자인을 구축한다.
8. **건전한 수익화:** 현금성 배팅이나 환전 없이 플레이 및 수집 중심으로 설계한다.
9. **전체 기획과 MVP 제작 분리:** 모든 생물을 마스터 리스트에 등록하되, 초기에는 대표 14종으로 슈팅의 재미를 검증하고 검증된 공통 시스템을 활용해 나머지 생물을 확장한다.

---

# 최종 프로젝트 비전
> 아트 참고 키워드: premium polished cute 3d underwater mobile game promotional key art adorable orange clownfish blue tang puffer fish smiling giant shark magical whale colorful coral reef bubbles sun rays vibrant fantasy ocean landscape cinematic composition

**FISH POP!**

**Shoot! Catch! Collect!**

**쏘고! 잡고! 모으는! 나만의 신비로운 바닷속 세상!**

---

## 기획 총평 및 개발 우선순위 제안

개인적으로 FISH POP!의 가장 큰 장점은 **현재 확보한 84개 해양생물 리스트 전체를 하나의 게임 안에서 자연스럽게 활용할 수 있다는 점**이라고 생각합니다.

특히 태식님이 기존 슬롯게임 제작에서 쌓아온 기대감 조성, 보상 타이밍, 화려한 피니시 연출 등의 경험을 활용하면 일반적인 캐주얼 물고기 게임과 확실히 차별화할 수 있습니다.

다만 이번 기획서는 장기적인 확장 비전까지 포함한 마스터 기획서이므로, 처음부터 모든 기능을 개발하는 것은 추천하지 않습니다. 무기 수치, 보상 경제, 해역 구성, 출시 일정 등은 제가 제안한 초기 설계값이며 실제 플레이 테스트를 통해 확정해야 합니다.

**가장 먼저 개발해야 할 것은 물고기를 쏘고, 맞히고, 포획하는 순간의 재미입니다.**

제가 추천하는 실제 개발 순서는 다음과 같습니다.

**STEP 00. 전체 콘텐츠 목록 및 MVP 대상 확정**
전체 생물 마스터 리스트 등록 · 14종 MVP 지정 · 개발 및 검증 상태 관리

**STEP 01. 핵심 슈팅 프로토타입**
더미 물고기 · 대포 · 발사체 · 포획 판정

**STEP 02. 물고기 3D 제작 파이프라인 구축**
MVP 대상 우선 AI 콘셉트 · Blender 모델링 · 리깅 · Unity 등록

**STEP 03. 포획 및 보스 연출 고도화**
콤보 · 피버 · 보스 등장 · 피니시 연출

**STEP 04. 메타 콘텐츠 개발**
도감 · 장비 성장 · 아쿠아리움

**STEP 05. 콘텐츠 확장 및 정식 출시**
검증된 공통 시스템을 기반으로 생물 순차 확장 · 신규 해역 · 수익화 · Google Play (출시 및 후속 업데이트 수량은 35절 기준)

이 순서로 진행하면 초기에 불필요한 리소스 제작 비용을 줄이면서 게임의 성공 가능성을 검증할 수 있습니다.

**FISH POP!은 대만식 피쉬 슈팅 게임을 기반으로 하되, 독자적인 캐주얼 게임 IP로 성장시키는 것을 최종 목표로 삼으면 좋겠습니다.**
