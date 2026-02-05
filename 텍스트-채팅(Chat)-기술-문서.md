# 텍스트 채팅(Chat) 기술 문서

## 1. 개요

'Chat' 도메인은 사용자들이 실시간으로 텍스트 메시지를 주고받는 기능을 담당합니다. <br>
기능적으로 모든 사용자가 소통하는 '글로벌 채팅'과 특정 방의 참여자들만 소통하는 '방 채팅'으로 나뉩니다.

이 도메인은 별도의 REST API 없이 **웹소켓(WebSocket)**을 통해서만 동작하며, 채팅 내역은 영구 저장되지 않고 **Redis**에 각 방마다 최신 30개까지만 단기 캐시됩니다.

---

## 2. 백엔드 (BE)

### 2.1. 주요 컴포넌트 및 책임

| 컴포넌트             | 파일                 | 주요 책임                                                                              |
| -------------------- | -------------------- | -------------------------------------------------------------------------------------- |
| **`ChatGateway`**    | `chat.gateway.ts`    | 웹소켓 이벤트를 수신하는 진입점. (`chat:global:send`, `chat:room:send`)                |
| **`ChatService`**    | `chat.service.ts`    | 핵심 비즈니스 로직 담당. (비속어 필터링, 메시지 브로드캐스트, 명령어 처리, Redis 저장) |
| **`ChatRepository`** | `chat.repository.ts` | Redis를 이용한 채팅 메시지 저장 및 조회 담당. (Redis 'Capped List' 구현)               |

**참고**: `ChatController`는 존재하지 않으며, 이는 HTTP API의 부재를 의미합니다.

### 2.2. 웹소켓 이벤트 흐름: `chat:room:send` (방 채팅)

1.  **수신**: 클라이언트가 `chat:room:send` 이벤트를 통해 메시지(`{ room_id, message }`)를 전송합니다.
2.  **권한 검증**: `ChatGateway`는 `RoomService`를 통해 요청자가 해당 `room_id`에 실제로 참여 중인지 확인합니다.
3.  **명령어 확인**: 메시지가 `/ban`으로 시작하는지 확인하고, 방장일 경우 `processBanCommand`를 통해 대상 유저를 강제 퇴장시킵니다. **(미 문서화된 기능)**
4.  **비속어 필터링**: `CurseWordService`를 통해 메시지에 포함된 비속어를 필터링(`*`)합니다.
5.  **브로드캐스트 (Broadcast)**: 메시지를 보낸 사람을 **제외한** 방 안의 모든 참여자에게 `chat:room:new-message` 이벤트로 필터링된 메시지를 전송합니다.
6.  **저장 (Redis)**: `chatService.saveRoomChatMessage` 메소드가 호출되어, `ChatRepository`를 통해 `room:{roomId}:recents` 라는 키의 Redis `List`에 메시지를 저장합니다. 이 리스트는 항상 최신 30개의 메시지만을 유지합니다.
7.  **송신자에게 응답 (Ack)**: `ChatGateway`는 송신자에게 처리가 완료되었음을 알리는 응답(Acknowledgement)을 보냅니다.

### 2.3. 데이터 관리

- 모든 채팅 기록은 `ChatRepository`에 의해 Redis의 'Capped List'에 단기 저장되며, `getRoomChatRecents(roomId)` 메소드를 통해 조회할 수 있습니다.

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류         | 이름                | 역할                                                                                                          |
| ------------ | ------------------- | ------------------------------------------------------------------------------------------------------------- |
| **서비스**   | `RoomChatService`   | '방 채팅'의 웹소켓 로직을 담당합니다.                                                                         |
| **서비스**   | `GlobalChatService` | '글로벌 채팅'의 웹소켓 로직을 담당합니다.                                                                     |
| **훅**       | `useRoomChat`       | `RoomChatService`와 React UI 컴포넌트를 연결합니다. 방 참여자 변경 등 `roomStore` 업데이트 역할도 수행합니다. |
| **스토어**   | `chatPanelStore`    | 채팅 패널의 UI 상태(위치, 크기, 표시 여부)를 관리하는 Zustand 스토어입니다.                                   |
| **컨테이너** | `ChatPanel`         | 채팅 UI를 감싸는 제네릭한 패널 컨테이너입니다.                                                                |
| **컨테이너** | `LocalChatPanel`    | `useRoomChat` 훅을 사용하여 지역 채팅을 통합하고 `ChatPanel`을 렌더링합니다.                                  |
| **컨테이너** | `GlobalChatPanel`   | `GlobalChatService`를 사용하여 글로벌 채팅을 통합하고 `ChatPanel`을 렌더링합니다.                             |
| **컴포넌트** | `ChatBubbles`       | 채팅 메시지 목록을 표시하는 컴포넌트입니다.                                                                   |

### 3.2. 상태 관리 아키텍처

- **`chatPanelStore` (Zustand)**: 채팅 패널의 위치, 확장/축소 여부 등 순수한 UI 상태만을 담당하며, 이 상태는 `localStorage`에 저장되어 유지됩니다.
- **`GlobalChatService` (Service)**: 글로벌 채팅의 모든 웹소켓 통신 로직을 캡슐화하는 싱글턴 서비스입니다. `WebSocketService`를 추상화하며, 옵저버 패턴을 통해 구독자에게 이벤트(새 메시지 등)를 알립니다. `useGlobalChat` 훅은 존재하지 않습니다.
- **`RoomChatService` (Service)**: 방 채팅의 웹소켓 통신 로직을 담당합니다.
- **`WebSocketService` (Service)**: `fe/src/app/services/websocket.service.ts`에 위치하며, `socket.io` 연결을 중앙에서 관리하는 정적 싱글턴 클래스입니다. `AuthService`를 통해 연결 라이프사이클을 제어하고, `GlobalChatService`, `RoomChatService` 등의 상위 서비스에 범용 인터페이스를 제공합니다.
- **연결 계층 (`useRoomChat` 훅)**: `useRoomChat` 훅이 `RoomChatService`와 UI 컴포넌트를 연결하는 '다리' 역할을 합니다. `RoomChatService`로부터 콜백을 통해 데이터를 받아 자신의 `useState`에 저장하고, 이 상태를 UI 컴포넌트에 제공하여 렌더링을 유발합니다. 또한, 방 참여자 변경 등 `roomStore`를 업데이트하는 역할도 수행합니다.

### 3.3. 데이터 흐름: 메시지 수신 과정

1.  서버가 `chat:room:new-message` 이벤트를 클라이언트로 보냅니다.
2.  `RoomChatService`가 이 이벤트를 수신하고, 등록된 `onMessage` 콜백을 실행합니다.
3.  `useRoomChat` 훅이 이 콜백을 통해 새 메시지 데이터를 전달받습니다.
4.  훅은 `setChats(...)`를 호출하여 자신의 지역 상태(`chats` 배열)를 업데이트합니다.
5.  훅의 상태가 변경되었으므로, 이 훅을 사용하는 `ChatBubbles.tsx` 같은 UI 컴포넌트가 리렌더링되어 화면에 새로운 메시지가 표시됩니다.
