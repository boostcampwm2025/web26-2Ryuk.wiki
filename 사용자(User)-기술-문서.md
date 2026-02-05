# 사용자(User) 기술 문서

## 1. 개요

'User' 도메인은 애플리케이션 내 사용자의 기본 정보와 속성을 정의하고 관리합니다.

백엔드에는 독립적인 `UserController`나 `UserService`가 존재하지 않으며, `User` 엔티티와 `TypeORM Repository`가 다른 도메인 서비스(예: `AuthService`)에 주입되어 사용자 데이터를 간접적으로 관리합니다. <br>
프론트엔드에서는 인증된 사용자 데이터는 `Auth` 도메인의 `authStore`를 통해 전역적으로 관리되며, 다른 사용자 정보는 필요시 `UserService`를 통해 조회됩니다.

---

## 2. 백엔드 (BE)

### 2.1. 데이터 모델 (SQL - TypeORM Entity)

- **`User` (`user` 테이블)**: `user.entity.ts` 파일에 정의된 `User` 엔티티는 데이터베이스에 저장되는 개별 사용자 레코드의 구조를 정의합니다.
    - **주요 필드**: `id` (UUID), `email` (고유), `github_id` (고유), `google_id` (고유), `nickname` (고유), `profile_image`, `role` (`USER`, `ADMIN`), `is_blacklisted`, `warning_count` 등이 포함됩니다.
    - `email`, `github_id`, `google_id`, `nickname` 필드에는 `unique` 제약 조건이 설정되어 데이터 무결성을 보장합니다.

### 2.2. 사용자 데이터 접근 방식

'User' 도메인만을 위한 독립적인 서비스나 컨트롤러가 없으므로, 사용자 데이터에 대한 접근은 다음 방식으로 이루어집니다.

- **`AuthService`**: 인증 과정에서 `TypeORM Repository<User>`를 주입받아 사용자를 조회하거나 신규 생성하며, JWT 페이로드에 `userId`를 담습니다.
- **`RoomService`**: 사용자가 방에 입장할 때 `userRepository`를 통해 사용자 프로필 정보(닉네임, 이미지 등)를 데이터베이스에서 조회하여 Redis에 캐시합니다. 이후 `Room` 도메인의 실시간 로직에서 이 캐시된 데이터를 활용합니다.
- **`ChatService`, `GameService`**: 직접 `userRepository`에 접근하지 않고, `RoomService`가 Redis에 캐시해둔 사용자 데이터를 활용하여 채팅 메시지 발신자 정보나 게임 참가자 프로필 등을 표시합니다. 이는 백엔드 서비스 간의 강한 결합을 피하고 성능을 최적화하는 데 기여합니다.

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류           | 이름          | 역할                                                                         |
| -------------- | ------------- | ---------------------------------------------------------------------------- |
| **스토어**     | `authStore`   | 현재 인증된 사용자의 **프로필 정보 및 인증 상태**를 관리하는 Zustand 스토어. |
| **API 서비스** | `UserService` | `authStore`에 데이터를 제공하거나, 필요시 다른 사용자의 프로필을 조회.       |

### 3.2. API 상호작용

- **현재 인증된 사용자 정보 조회 (`UserService.getMe`)**:
    - `GET /api/auth/me` 엔드포인트를 호출하여 현재 로그인된 사용자의 프로필 정보를 가져옵니다.
    - `AuthProvider`를 통해 앱 로드 시 `authStore.initialize()`에서 호출되어 `authStore`에 사용자 데이터를 채웁니다.
- **특정 사용자 프로필 조회 (`UserService.getUserById`)**:
    - `GET /api/users/:userId/profile` 엔드포인트를 호출하여 특정 `userId`를 가진 사용자의 프로필 정보를 가져옵니다.

### 3.3. 상태 관리 아키텍처

- **`authStore` (Zustand)**:
    - 사용자의 `isAuthenticated`, `userId`, `user` 객체를 관리하는 **Single Source of Truth**입니다.
    - `persist` 미들웨어로 상태를 `localStorage`에 저장, 페이지 새로고침 시 로그인 세션을 유지합니다.
    - `authStore`에 저장된 `user` 정보는 앱 전반의 UI 컴포넌트(예: 내 프로필 표시, 메시지 발신자 정보)에서 구독하여 사용됩니다.
- **다른 사용자 프로필**:
    - 다른 사용자 프로필을 위한 별도의 전역 `Zustand` 스토어는 없습니다.
    - 다른 사용자 정보는 주로 도메인별 스토어의 일부(예: `roomStore`의 `participants`)로 포함되거나, `UserService.getUserById()`를 통해 필요할 때 조회되어 해당 컴포넌트의 지역 상태로 관리됩니다.
