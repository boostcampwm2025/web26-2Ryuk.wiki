# 방(Room) 기술 문서

## 1. 개요

'Room' 도메인은 사용자들이 모여 실시간으로 소통(채팅, 음성)하고 상호작용하는 가상 공간을 제공합니다. <br>
사용자는 방을 만들거나, 공개된 방 목록에서 원하는 방에 참여할 수 있습니다. 모든 상태는 실시간으로 동기화됩니다.

---

## 2. 백엔드 (BE)

### 2.1. 주요 컴포넌트 및 책임

| 컴포넌트                      | 파일                           | 주요 책임                                                                |
| ----------------------------- | ------------------------------ | ------------------------------------------------------------------------ |
| **`RoomController`**          | `room.controller.ts`           | HTTP 요청을 처리하는 API 엔드포인트 제공. (방 생성, 조회, 삭제 등)       |
| **`RoomService`**             | `room.service.ts`              | 핵심 비즈니스 로직 담당. (방 생명주기, 사용자 입장/퇴장, 호스트 이전 등) |
| **`RoomGateway`**             | `room.gateway.ts`              | 웹소켓 연결 및 실시간 이벤트 수신. (`room:join`, `room:leave`)           |
| **`RoomNotificationService`** | `room-notification.service.ts` | 특정 방의 모든 클라이언트에게 웹소켓 이벤트를 브로드캐스트.              |
| **`RoomRepository`**          | `room.repository.ts`           | 데이터 영속성 관리. Redis와의 모든 상호작용을 추상화.                    |

### 2.2. 데이터 모델 (Redis)

TypeORM 같은 ORM 엔티티 대신, Redis를 주 데이터 저장소로 사용합니다.

- **Room (`Hash`)**: `room:{roomId}` 키에 방의 메타데이터(제목, 호스트 ID, 인원수 등)를 저장.
- **Room Members (`Set`)**: `room:{roomId}:members` 키에 해당 방에 참여한 모든 `userId`를 저장.
- **Member Details (`Hash`)**: `room:{roomId}:members:{userId}` 키에 방 내에서 사용되는 사용자 상태 정보를 저장.
- **Room Blacklist (`Set`)**: `room:{roomId}:blacklist` 키에 해당 방에서 추방된 `userId` 목록을 저장합니다.

### 2.3. REST API 엔드포인트 (`RoomController`)

| Method   | Path                           | 설명                                                       |
| -------- | ------------------------------ | ---------------------------------------------------------- |
| `POST`   | `/api/rooms`                   | 새 대화방을 생성합니다.                                    |
| `PATCH`  | `/api/rooms/:roomId`           | 기존 대화방의 정보를 수정합니다. (호스트 전용)             |
| `DELETE` | `/api/rooms/:roomId`           | 대화방을 삭제합니다. (호스트 전용)                         |
| `GET`    | `/api/rooms/all`               | 모든 'local' 타입의 방 목록을 조회합니다.                  |
| `GET`    | `/api/rooms/search`            | 키워드로 방을 검색합니다.                                  |
| `GET`    | `/api/rooms/me`                | 내가 현재 참여 중인 방의 ID를 조회합니다.                  |
| `GET`    | `/api/rooms/:id`               | 특정 방의 상세 정보를 조회합니다.                          |
| `GET`    | `/api/rooms/:id/join`          | 방에 입장하기 위한 사전 정보(비밀방 여부 등)를 조회합니다. |
| `POST`   | `/api/rooms/:id/validate-join` | 방 입장이 가능한지 최종 검증합니다. (정원, 비밀번호 등)    |

### 2.4. 웹소켓 이벤트

#### Client → Server

| Event        | 설명                           |
| ------------ | ------------------------------ |
| `room:join`  | 특정 방에 입장을 요청합니다.   |
| `room:leave` | 특정 방에서 퇴장을 요청합니다. |

#### Server → Client

| Event                     | 설명                                            |
| ------------------------- | ----------------------------------------------- |
| `room:participant_join`   | 새로운 사용자가 방에 입장했음을 알립니다.       |
| `room:participant_leave`  | 사용자가 방에서 나갔음을 알립니다.              |
| `room:participant_delete` | 호스트에 의해 방이 삭제되었음을 알립니다.       |
| `room:room_updated`       | 방 정보(제목, 설정 등)가 변경되었음을 알립니다. |
| `room:ban`                | 사용자가 방에서 추방되었음을 알립니다.          |

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류         | 이름              | 역할                                                                                                                                                                                      |
| ------------ | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **스토어**   | `roomStore`       | 현재 입장한 방의 모든 정보(ID, 제목, 참여자 목록 등)를 담는 **중앙 저장소(Single Source of Truth)** 입니다. `localStorage`에 방의 `id`만 저장하여 페이지 새로고침 시 재연결을 지원합니다. |
| **Provider** | `RoomProvider`    | 앱 로드 시 `roomStore`의 상태를 기반으로 이전 방 연결을 복원하는 **세션 복원 오케스트레이터** 역할을 합니다.                                                                              |
| **서비스**   | `RoomChatService` | 특정 방의 웹소켓 연결 및 이벤트(채팅, 방 관련)를 관리하는 **WebSocket 이벤트 매니저**입니다. `useRoom` 훅에 콜백 기반 API를 제공하여 상태 업데이트를 중개합니다.                          |
| **훅**       | `useRoom`         | `RoomChatService`에서 발생하는 이벤트를 구독하고, 수신된 데이터로 `roomStore`의 상태를 업데이트하여 UI와 상태를 동기화하는 **중개자 훅**입니다.                                           |

### 3.2. 상태 관리 아키텍처

- **`roomStore` (Zustand)**: UI 렌더링과 직접적으로 관련된 **반응형 메타데이터**(예: `isMicOn`, `isSpeaking`)를 관리합니다.
- **`VoiceStreamRegistry`**: `Zustand`에 저장할 수 없는 실시간 `MediaStream` 객체를 **비-반응형(Non-Reactive)으로 보관**하는 역할을 합니다.
- **`VoiceSessionManager`**: 두 상태 관리 객체와 시그널링 서비스 사이에서 데이터 흐름을 조율하는 **오케스트레이터** 역할을 수행하여 각 부분의 책임을 명확히 분리합니다.

### 3.3. 주요 기능별 플로우

#### 방 목록 조회 및 입장

1.  사용자가 방 목록 페이지에 접근하면 `RealtimeRoomsSection` 컴포넌트가 `roomService.getRooms()` API를 호출하여 방 목록을 가져옵니다.
2.  사용자가 특정 방(`RoomCard`)을 클릭하면 `roomEntry` 훅이 실행됩니다.
3.  `roomEntry` 훅은 `roomService.validateJoin()` API로 입장 가능 여부를 검증합니다.
4.  검증이 성공하면, `roomChatService.subscribe()`가 호출됩니다.
5.  `subscribe` 메소드는 `room:join` 웹소켓 이벤트를 서버로 보내고, 서버로부터 오는 실시간 이벤트들을 수신할 리스너들을 등록합니다.
6.  이 과정에서 `roomStore`의 상태가 업데이트되고, 사용자는 방에 입장한 것으로 처리됩니다.

#### 실시간 동기화

1.  한 사용자가 방에 입장했다고 가정합니다.
2.  서버는 해당 방의 모든 클라이언트에게 `room:participant:join` 이벤트를 브로드캐스트합니다.
3.  각 클라이언트의 `RoomChatService`가 이 이벤트를 수신합니다.
4.  `RoomChatService`는 수신한 참여자 데이터를 사용하여 `roomStore`의 `addParticipant` 액션을 호출합니다.
5.  `roomStore`의 `participants` 상태 배열이 업데이트됩니다.
6.  `roomStore`를 구독하고 있던 참여자 목록 UI 컴포넌트가 자동으로 리렌더링되어 새로운 참여자를 화면에 표시합니다.
7.  참여자 퇴장(`room:participant:leave`), 방 삭제(`room:participant:delete`) 등 다른 모든 실시간 이벤트도 동일한 메커니즘으로 처리되어 UI와 상태의 일관성을 유지합니다.
