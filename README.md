# 2D Side-Scroll Shooter

> 2D 횡스크롤 슈팅 플랫포머 | Unity 6 (URP 2D) | 개인 프로젝트

적을 처치하고 오브젝트를 파괴하며 스테이지를 클리어하는 2D 횡스크롤 슈팅 플랫포머 게임입니다.

---

## 게임 개요

| 항목 | 내용 |
|---|---|
| 장르 | 2D 횡스크롤 슈팅 플랫포머 |
| 엔진 | Unity 6 (6000.0.42f1), URP 2D |
| 개발 기간 | 2025.05.15 ~ 2025.05.26 |
| 팀 구성 | 개인 |
| 플랫폼 | PC (Windows) |

## 씬 구성

```
Title → GameStart → Stage1 → Stage2 → GameOver (Clear / Over)
```

## 조작법

| 키 | 동작 |
|---|---|
| `←→` / `A D` | 이동 |
| `Left Alt` | 점프 |
| `↓` / `S` | 앉기 |
| `Left Ctrl` | 발사 (앉은 상태에서도 가능) |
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
- **피격 처리**: 무적 프레임, 스프라이트 깜빡임(코루틴), 피격 방향 기반 넉백
- **체력 0**: GameOver 씬 자동 전환
- **Idle 감지**: 3초 이상 입력이 없으면 대기 애니메이션 전환

### 적
- 플레이어 방향 추적 이동, 이동 방향에 따른 스프라이트 플립
- 체력바 UI (피격 시 표시), 사망 애니메이션 후 지연 제거

### 파괴 오브젝트 · 점수
- 총알 피격으로 파괴되는 오브젝트
- **Kill Score**(적 처치 수 × 10) + **Break Score**(오브젝트 파괴) = **Final Score**, GameOver 씬에 표시
- 실행 중 최고 점수(High Score)를 기록해 함께 표시

---

## 스크립트 구성 (`Assets/Create/Script`)

| 스크립트 | 역할 |
|---|---|
| `PlayerAction` / `PlayerResource` / `PlayerInteractor` | 이동·발사 / 체력·탄약 / 상호작용 |
| `Bullet`, `Enemy`, `ObjectManager` | 총알, 적, 파괴 오브젝트 |
| `GameManager`, `ScoreManager`, `StageData` | 게임 흐름, 점수, 스테이지 데이터 |
| `UIManamger`, `MenuManager`, `Title` | HUD, 일시정지 메뉴, 타이틀 |
| `CameraController`, `Potal` | 카메라 추적, 스테이지 이동 포털 |

## 기술 스택

- **Engine**: Unity 6, URP 2D
- **Language**: C#

## 사용 에셋

Cainos Pixel Art Platformer, Gothicvania, SunnyLand, Warped Caves, Medieval Pixel Art (Free), Thaleah Pixel Font
