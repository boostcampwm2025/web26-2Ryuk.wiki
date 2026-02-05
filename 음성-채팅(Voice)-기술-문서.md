# 음성 채팅(Voice) 기술 문서

## 1. 개요

'Voice' 도메인은 WebRTC 기반의 실시간 음성 채팅 기능을 담당합니다. <br>
별도의 REST API 없이 **웹소켓(WebSocket)**을 통해서만 동작하며, WebRTC 미디어 서버 라이브러리인 **Mediasoup**을 제어하는 시그널링 서버 역할을 합니다. <br>
모든 미디어 리소스의 메타데이터는 **Redis**에 기록되어 상태를 추적하고 리소스 누수를 방지합니다.

---

## 2. 백엔드 (BE)

### 2.1. 주요 컴포넌트 및 책임

| 컴포넌트           | 파일               | 주요 책임                                                                                |
| ------------------ | ------------------ | ---------------------------------------------------------------------------------------- |
| **`VoiceGateway`** | `voice.gateway.ts` | 클라이언트로부터 WebRTC 시그널링 이벤트를 수신하는 진입점.                               |
| **`VoiceService`** | `voice.service.ts` | Mediasoup Worker 및 미디어 리소스(Router, Transport 등)의 생명주기를 관리하는 핵심 로직. |

### 2.2. WebRTC 시그널링 흐름

클라이언트와 서버는 Mediasoup을 통해 오디오 스트림을 교환하기 위해 다음과 같은 표준 시그널링 절차를 따릅니다.

1.  **`voice:router:capabilities` (서버 능력 교환)**
    - 클라이언트가 방에 입장하면, 가장 먼저 서버의 Mediasoup 라우터가 어떤 미디어 코덱을 지원하는지 문의합니다.

2.  **`voice:transport:create` (전송 채널 생성)**
    - 클라이언트는 자신의 미디어를 서버로 보내기 위한 '송신용(producing)' 채널과, 다른 사람의 미디어를 받기 위한 '수신용(consuming)' 채널, 총 2개의 `WebRtcTransport` 생성을 서버에 요청합니다.

3.  **`voice:transport:connect` (전송 채널 연결)**
    - 생성된 각 채널에 대해, 클라이언트는 자신의 암호화 정보(DTLS parameters)를 서버에 알려주어 보안 연결을 설정합니다.

4.  **`voice:producer:create` (오디오 스트림 송신 시작)**
    - 클라이언트가 자신의 마이크 오디오를 '송신용' 채널을 통해 서버로 보내기 시작합니다.
    - 서버는 이 오디오 스트림을 나타내는 `Producer` 객체를 생성합니다.
    - `VoiceGateway`는 이 사실을 `voice:producer:new` 이벤트를 통해 방 안의 **다른 모든 참여자**에게 알립니다.

5.  **`voice:consumer:create` (오디오 스트림 수신 시작)**
    - 다른 참여자의 `voice:producer:new` 이벤트를 수신한 클라이언트는, 해당 오디오를 듣기 위해 '수신용' 채널을 통해 `Consumer` 생성을 요청합니다.
    - 서버는 요청된 `Producer`의 오디오를 클라이언트에게 전달하는 `Consumer` 객체를 생성하여 응답합니다.

이 과정을 통해 각 클라이언트는 자신의 오디오를 서버에 보내고(1개의 Producer), 다른 모든 참여자들의 오디오를 각각 수신(N-1개의 Consumer)하게 됩니다.

### 2.3. 상태 및 리소스 관리 (`VoiceService`)

- **상태 관리**: 실제 Mediasoup 객체는 **In-Memory `Map`**에, 관련 메타데이터는 **Redis**에 저장하는 하이브리드 방식을 사용합니다.
- **리소스 정리**: 사용자가 정상/비정상 종료 시, Redis에 기록된 메타데이터를 기반으로 해당 유저가 사용하던 모든 Mediasoup 리소스(Transport, Producer 등)를 찾아 정리하여 리소스 누수를 방지하는 강력한 정리 메커니즘을 갖추고 있습니다.
- **서버 재시작 시 복원 전략**: 서버 재시작으로 인메모리 Mediasoup 객체가 손실될 경우, `VoiceService`는 Redis에 존재하는 라우터 정보를 바탕으로 새로운 Mediasoup 라우터를 생성합니다. 이는 기존 세션 복구보다는 서비스의 빠른 재활성화를 우선하는 **"Fresh-Start" 전략**을 따릅니다.

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류           | 이름                   | 역할                                                                             |
| -------------- | ---------------------- | -------------------------------------------------------------------------------- |
| **매니저**     | `VoiceSessionManager`  | 음성 채팅 세션의 전체 생명주기(`start`, `stop`)를 관리하는 **오케스트레이터**.   |
| **서비스**     | `VoiceService`         | 실제 WebRTC 시그널링 이벤트를 서버와 주고받는 **저수준 통신** 담당.              |
| **레지스트리** | `VoiceStreamRegistry`  | `userId`와 실제 `MediaStream` 오디오 객체를 매핑하여 보관.                       |
| **스토어**     | `voiceStore`           | 음성 채팅 UI의 상태(참여자, 음소거 여부 등)를 관리하는 Zustand 스토어.           |
| **컴포넌트**   | `RoomVoiceChat`        | 음성 채팅 UI 전체를 감싸는 메인 컨테이너.                                        |
| **컴포넌트**   | `RoomVoiceChat`        | 음성 채팅 UI 전체를 감싸는 메인 컨테이너.                                        |
| **컴포넌트**   | `VoiceAudioLayer`      | 수신된 오디오 스트림을 실제 `<audio>` 태그로 렌더링하여 재생.                    |
| **컴포넌트**   | `VoiceParticipantCard` | 개별 참여자의 UI (아바타, 이름, 발화 상태, 오디오 컨트롤)를 렌더링하는 컴포넌트. |

### 3.2. 세션 시작 및 데이터 흐름

1.  **세션 시작**: 사용자가 방에 입장하면 `RoomProvider`가 `voiceSessionManager.start(roomId)`를 호출하며 전체 음성 채팅 세션이 시작됩니다.
2.  **시그널링**: `VoiceSessionManager`는 `VoiceService.joinVoiceChannel()`을 호출하고, `VoiceService`는 백엔드 명세에서 설명한 WebRTC 시그널링 절차를 순차적으로 수행합니다.
3.  **오디오 수신 및 상태 분리**:
    - `VoiceService`가 다른 사용자의 오디오 트랙(`MediaStreamTrack`)을 수신하면, `voiceStreamRegistry.attachTrack()`을 호출하여 **실제 오디오 객체를 레지스트리에 저장**합니다.
    - 동시에, `VoiceService`는 `'producer-added'` 이벤트를 `VoiceSessionManager`에 알립니다.
    - `VoiceSessionManager`는 `voiceStore.addUser()`를 호출하여 **Zustand 스토어의 UI 상태를 업데이트**합니다.
4.  **UI 렌더링**:
    - `voiceStore`의 상태 변경으로 인해 UI 컴포넌트가 리렌더링되어 새 참여자가 목록에 표시됩니다.
    - 새 참여자를 위한 `VoiceAudioLayer` 컴포넌트는 `voiceStreamRegistry.getStream()`을 통해 **실제 오디오 객체**를 가져와 `<audio>` 태그에 연결하여 소리를 재생합니다.

### 3.3. 상태 관리 아키텍처

- **`voiceStore` (Zustand)**: UI 렌더링과 직접적으로 관련된 **반응형 메타데이터**(예: `isMicOn`, `isSpeaking`)를 관리합니다.
- **`VoiceStreamRegistry`**: `Zustand`에 저장할 수 없는 실시간 `MediaStream` 객체를 **비-반응형(Non-Reactive)으로 보관**하는 역할을 합니다.
- **`VoiceSessionManager`**: 두 상태 관리 객체와 시그널링 서비스 사이에서 데이터 흐름을 조율하는 **오케스트레이터** 역할을 수행하여 각 부분의 책임을 명확히 분리합니다.
