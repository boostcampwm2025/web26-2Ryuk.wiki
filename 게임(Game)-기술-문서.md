# 게임(Game) 기술 문서

## 1. 개요

'Game' 도메인은 사용자들이 방 안에서 실시간으로 상호작용하는 미니게임을 플레이하는 기능을 담당합니다.

이 모듈은 **하이브리드 구조**를 가집니다.

- **REST API**: 플레이 가능한 전체 게임의 마스터 목록 조회, 게임별 랭킹/기록 조회 기능을 제공합니다.
- **WebSocket**: 게임 로비 생성부터 플레이, 결과 집계까지 모든 실시간 상호작용을 처리합니다.

데이터 관리는 실시간 상태는 **Redis**에, 영구 기록은 **SQL 데이터베이스(TypeORM)** 에 저장하는 하이브리드 방식을 채택하여 성능과 데이터 정합성을 모두 확보합니다.

---

## 2. 백엔드 (BE)

### 2.1. 데이터 모델

- **SQL (TypeORM)**:
    - `Game` (`game` 테이블): '경쟁 게임 A' 등 플레이 가능한 게임의 종류를 정의하는 마스터 테이블. `id` 컬럼에는 `@PrimaryUuidColumn()` 데코레이터를 사용하여 UUID를 자동으로 생성하고 Primary Key로 지정합니다.
    - `GameRecord` (`game_record` 테이블): 게임 종료 후, 각 사용자의 최종 점수를 영구적으로 저장하는 기록 테이블.
- **Redis (실시간 상태)**:
    - 게임 로비 상태(모집 여부 등), 참여자 목록 및 준비 상태, 실시간 점수 및 랭킹을 `Hash`와 `Sorted Set`을 이용해 관리합니다.
    - **상세 활용**:
        - **게임 참가자 정보**: `game:{roomId}:participants` (Hash)에 `userId`별 닉네임, 프로필 이미지, 준비 상태 등을 저장.
        - **실시간 점수**: `game:{roomId}:scores` (Sorted Set)에 `userId`별 실시간 점수를 저장하여 랭킹 및 최고 점수 조회에 활용.
        - **게임 모집 상태**: `game:{roomId}:recruiting` (String)에 모집 여부 플래그 저장.
        - **선택된 게임 정보**: `game:{roomId}:selectedGame` (Hash)에 현재 방에서 선택된 게임의 상세 정보 저장.
        - **매크로 감지 로그**: `game:{roomId}:inputLogs:{userId}` (List)에 사용자별 입력 타임스탬프와 델타 값을 저장하여 매크로 감지 로직에 활용.
        - **입력 동결 상태**: `game:{roomId}:frozen:{userId}` (String)에 매크로 감지로 인한 입력 동결 만료 시간 저장.

### 2.2. 핵심 컴포넌트 및 책임

| 컴포넌트                   | 파일                        | 주요 책임                                                                                                     |
| :------------------------- | :-------------------------- | :------------------------------------------------------------------------------------------------------------ |
| **`GameController`**       | `game.controller.ts`        | `GET /api/games/all` (게임 목록 조회) API 제공.                                                               |
| **`GameRecordController`** | `game-record.controller.ts` | `GET /api/game-records/:game_id` (게임별 랭킹 조회) API 제공.                                                 |
| **`GameGateway`**          | `game.gateway.ts`           | 게임 생명주기(모집, 준비, 시작, 입력, 종료) 관련 모든 웹소켓 이벤트를 수신하는 진입점.                        |
| **`GameService`**          | `game.service.ts`           | Redis와 SQL DB를 이용해 실제 게임 로직을 처리하고, 결과를 저장하며, 게이트웨이를 통해 상태를 브로드캐스트.    |
| **`GameBroadcastService`** | `game-broadcast.service.ts` | 게임 관련 웹소켓 이벤트(참가자 상태, 게임 시작/종료 등)를 클라이언트에게 브로드캐스트.                        |
| **`GameTimerService`**     | `game-timer.service.ts`     | 게임 시작/종료 타이머 스케줄링 및 실시간 게임 상황 브로드캐스트 주기 관리.                                    |
| **`GameRecordRepository`** | `game-record.repository.ts` | `GameRecord` 엔티티의 CRUD 작업 및 최고 점수 기반 upsert 저장 로직 구현. `GameService`에서 사용.              |
| **`GameRecordService`**    | `game-record.service.ts`    | 게임별 랭킹 조회, 페이지네이션, 사용자 랭킹 계산 등 핵심 비즈니스 로직 담당. `GameRecordController`에서 사용. |

### 2.3. 게임 생명주기 흐름 (WebSocket)

1.  **모집 (`game:recruit`)**: 방장이 로비를 열면, Redis에 `is_recruiting` 플래그가 설정됩니다.
2.  **참가 및 준비 (`game:join`, `game:ready`)**: 플레이어들의 상태가 Redis에 기록됩니다.
3.  **게임 시작 (`game:start`)**:
    - 방장이 게임 시작을 요청하면, `GameService`가 최소 인원 등 시작 조건을 검사합니다.
    - `setTimeout`으로 게임 종료를 예약하고, Redis의 점수를 0으로 초기화합니다.
4.  **게임 플레이 (`game:realtime`)**:
    - 플레이어의 입력이 들어오면 Redis의 점수를 즉시 업데이트(`zIncrBy`)합니다.
    - `setInterval`을 이용해 0.3초마다 집계된 게임 상황(랭킹 등)을 모든 클라이언트에게 브로드캐스트합니다.
    - **매크로 감지**: '비커 채우기' 게임에 한해, 사용자 입력의 매크로 여부를 감지합니다. 총 스페이스바 입력 횟수, 스페이스바 입력 횟수(delta)의 표준편차 등을 분석하여 비정상적인 패턴을 탐지하며, 이에 따라 경고, 3초 동결, 영구 동결 등의 제재를 가합니다.
5.  **게임 종료 및 결과 처리**:
    - 예약된 `setTimeout`이 실행되면, `GameService`는 Redis에서 최종 점수와 순위를 집계하여 클라이언트에게 브로드캐스트합니다.
    - **데이터베이스 트랜잭션**을 통해 `game_record` 테이블에 최종 점수를 안전하게 기록(기존 최고 기록보다 높을 경우에만 업데이트)합니다.
    - 모든 관련 Redis 키를 삭제하여 정리합니다.

### 2.4. 주요 상수

게임 로직의 중요한 설정값들은 `GameService` 내부에 상수로 정의되어 있습니다.

- **`GAME_START_DELAY_MS`**: 게임 시작 전 클라이언트에게 전달되는 지연 시간 (ms). (기본값: 5000ms)
- **`BEAKER_GAME_ID`**: '비커 채우기' 게임의 고유 ID. 특정 게임에 대한 로직 분기 처리 시 사용됩니다.
- **매크로 감지 관련 상수**:
    - `MACRO_DETECTION_WINDOW_MS`: 입력 빈도수 측정 주기 (1000ms).
    - `MAX_SPACES_PER_WINDOW`: `MACRO_DETECTION_WINDOW_MS` 내 허용되는 최대 스페이스바 입력 횟수 (17회).
    - `MACRO_DELTA_STD_DEV_THRESHOLD`: 스페이스바 입력 횟수(delta)의 표준편차 임계값 (0.3).
    - `STRIKE_2_FREEZE_MS`: 매크로 2회 감지 시 입력 동결 시간 (3000ms).
    - `STRIKE_3_FREEZE_MS`: 매크로 3회 감지 시 입력 동결 시간 (999000ms, 사실상 영구 동결).

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류         | 이름                    | 역할                                                            |
| ------------ | ----------------------- | --------------------------------------------------------------- |
| **서비스**   | `GameService`           | 게임 목록 조회(REST) 및 게임 생명주기(WebSocket) 통신 담당.     |
| **서비스**   | `GameRecordService`     | 게임 기록/랭킹 조회(REST) 통신 담당.                            |
| **훅**       | `useGame`               | `GameService`와 `gameStore`를 연결하는 **중앙 오케스트레이터**. |
| **스토어**   | `gameStore`             | 활성화된 게임 세션의 모든 **데이터**를 저장하는 Zustand 스토어. |
| **컴포넌트** | `GameCardGrid`          | 플레이 가능한 게임 목록을 보여주는 UI.                          |
| **컴포넌트** | `GameReadyModalContent` | 게임 로비 UI.                                                   |
| **컴포넌트** | `BeakerGameScreen`      | '비커 게임'의 실제 플레이 화면.                                 |

### 3.2. 상태 관리 아키텍처

- **`gameStore` (Zustand)**: 게임의 현재 국면(`gameState`), 시작 시간, 점수, 랭킹 등 **실시간 게임 세션 정보**를 관리하는 중앙 저장소입니다. `persist` 미들웨어를 통해 이 모든 정보를 `localStorage`에 저장하여, 페이지 새로고침해도 게임 상태가 복원되도록 합니다.
- **`useGame` (React 훅)**: 'Game' 도메인의 "두뇌" 역할을 하는 컨트롤러 훅입니다. `GameService`로부터 웹소켓 이벤트를 구독하고, 수신된 데이터에 따라 `gameStore`의 상태를 업데이트하는 모든 로직을 포함합니다. UI 컴포넌트는 이 훅이 제공하는 핸들러를 통해 서버로 이벤트를 보냅니다.

### 3.3. 데이터 흐름: 게임 시작 예시

1.  방장이 `GameStartButton`을 클릭하면, `useGame` 훅의 `handleGameStartButtonClick` 핸들러가 호출됩니다.
2.  핸들러는 `gameService.startGame()`을 호출하고, 서비스는 `game:start` 웹소켓 이벤트를 서버로 전송합니다.
3.  서버는 모든 클라이언트에게 `game:player:start` 이벤트를 브로드캐스트합니다. 이 이벤트에는 **서버 기준의 절대적인 시작 시간(`startTime`)** 이 포함됩니다.
4.  각 클라이언트의 `GameService`가 이벤트를 수신하고 `onStart` 콜백을 실행합니다.
5.  `useGame` 훅이 콜백을 통해 `startTime`을 받고, `gameStore`의 상태를 업데이트합니다.
6.  동시에, `useGame` 훅은 `watchDate` 유틸리티를 사용하여, `startTime`에 정확히 게임 상태를 `'play'`나 `'result'`로 전환하고 게임 화면으로 이동시키는 타이머를 설정합니다. 이는 클라이언트 간의 시간 오차를 없애고 공정한 게임 시작을 보장합니다.
