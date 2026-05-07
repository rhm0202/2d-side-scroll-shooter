# 2D_Game

> 2D 횡스크롤 슈팅 플랫포머 | Unity 2D | 개인 프로젝트

적을 처치하고 오브젝트를 파괴하며 스테이지를 클리어하는 2D 횡스크롤 슈팅 플랫포머 게임입니다.

---

## 게임 개요

| 항목 | 내용 |
|---|---|
| 장르 | 2D 횡스크롤 슈팅 플랫포머 |
| 엔진 | Unity (URP 2D) |
| 개발 기간 | 2025.05 |
| 팀 구성 | 개인 |
| 플랫폼 | PC (Windows) |

---

## 씬 구성

```
Title → GameStart → Stage1 → Stage2 → GameOver (Clear / Over)
```

---

## 조작법

| 키 | 동작 |
|---|---|
| `←→` | 이동 |
| `Alt` | 점프 |
| `↓` | 앉기 |
| `Ctrl` | 발사 (앉은 상태에서도 발사 가능) |
| `R` | 재장전 |
| `Space` | 상호작용 (포털 등) |
| `ESC` | 일시정지 |
| `Enter` | GameOver 화면에서 타이틀로 복귀 |

---

## 구현 시스템

### 플레이어
- **이동 / 점프 / 앉기**: Rigidbody2D 기반 물리 이동, 지면 감지(OverlapCircle)
- **발사**: 서 있는 상태와 앉은 상태에서 각각 다른 발사 위치(FirePoint) 사용
- **탄약 / 재장전**: 탄약 소진 시 자동 리로드, R키 수동 리로드, ScriptableObject로 데이터 관리
- **피격 처리**
  - 무적 프레임: 피격 후 일정 시간 추가 피격 방지
  - 스프라이트 깜빡임 (BlinkRoutine 코루틴)
  - 넉백: 피격 방향 기반 반발력 계산, 넉백 중 중복 넉백 방지 플래그
- **체력 0**: GameOver 씬 자동 전환
- **Idle 감지**: 3초 이상 이동 없을 시 대기 애니메이션 자동 전환

### 적
- 플레이어 방향으로 추적 이동
- 이동 방향에 따른 스프라이트 자동 플립
- 체력바 UI (오브젝트 크기에 따라 너비 자동 조정, 피격 시 표시)
- 사망 시 애니메이션 재생 후 지연 제거

### 파괴 오브젝트
- 체력 보유, 총알 피격 시 파괴
- 파괴 시 점수 기여 (ObjectScore)

### 점수 시스템
- **Kill Score**: 적 처치 수 × 10
- **Break Score**: 오브젝트 파괴 점수 합산
- **Final Score**: 전체 합산 후 GameOver 씬에 표시
- **High Score**: 세션 내 최고 점수 유지 (DontDestroyOnLoad)

### 포털 / 씬 전환
- 스테이지 끝 포털 도달 시 다음 씬으로 전환
- 마지막 스테이지 포털은 클리어 플래그 설정 → GameOver 씬에서 "Game Clear" 표시

### 데이터 관리
- `PlayerResource` (ScriptableObject): HP, 탄약, 아이템 수 통합 관리
- `GameManager` (Singleton + DontDestroyOnLoad): 씬 간 킬 수·스코어 유지

---

## 기술 스택

- **Engine**: Unity 2021 LTS, URP 2D
- **Language**: C#
- **Font**: DNFBitBit (픽셀 폰트)
- **Animation**: Unity Animator (Trigger / Bool 파라미터)

---

## 프로젝트 구조

```
Assets/
├── Create/
│   ├── Script/     # 게임 로직 스크립트 전체
│   ├── Prefab/     # 플레이어, 적, 총알 등 프리팹
│   ├── ani/        # 애니메이션 클립
│   ├── map/        # 타일맵 및 씬
│   └── data/       # ScriptableObject 데이터
├── MainAssets/     # 배경·오브젝트 아트 에셋
├── Font/           # DNFBitBit 픽셀 폰트
├── Sound/          # 효과음
└── Scenes/         # Title, GameStart, Stage1, Stage2, GameOver
```

---

## GitHub

[https://github.com/rhm0202/2D_Game](https://github.com/rhm0202/2D_Game)
