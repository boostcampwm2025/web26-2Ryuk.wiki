# 인증(Auth) 기술 문서

## 1. 개요

'Auth' 도메인은 **Passport.js** 라이브러리와 **JWT(JSON Web Token)** 를 기반으로 한 인증 시스템을 구현합니다. <br>
사용자는 **Google** 또는 **GitHub** 계정을 통한 OAuth 2.0 방식으로만 로그인할 수 있습니다. 인증된 사용자는 `httpOnly` 쿠키에 저장된 `accessToken`을 통해 세션을 유지합니다.

프론트엔드에서는 `Zustand` 스토어를 통해 인증 상태를 전역적으로 관리하며, 페이지 새로고침과 멀티탭 환경에서도 일관된 인증 경험을 제공합니다.

---

## 2. 백엔드 (BE)

### 2.1. 주요 컴포넌트 및 책임

| 컴포넌트             | 파일                                       | 주요 책임                                                                     |
| -------------------- | ------------------------------------------ | ----------------------------------------------------------------------------- |
| **`AuthController`** | `auth.controller.ts`                       | 로그인/로그아웃, OAuth 콜백 등 인증 관련 모든 REST API 엔드포인트를 제공.     |
| **`AuthService`**    | `auth.service.ts`                          | 유저 조회/생성, JWT 발급 등 핵심 비즈니스 로직 담당.                          |
| **`...Strategy`**    | `google.strategy.ts`, `github.strategy.ts` | 각 OAuth 제공자(Provider)의 인증 과정을 처리하는 Passport 전략.               |
| **`JwtStrategy`**    | `jwt.strategy.ts`                          | API 요청의 쿠키에서 `accessToken`을 추출하고 유효성을 검증하는 Passport 전략. |
| **`...Guard`**       | `AuthGuard`, `JwtAuthGuard`                | 각 전략을 사용하여 특정 API 엔드포인트를 보호하는 NestJS 가드.                |

### 2.2. 인증 흐름 (OAuth2 + JWT)

1.  **로그인 시작**: 프론트엔드에서 `GET /api/auth/google` (또는 `github`) API를 호출하면, `AuthGuard`가 사용자를 Google 로그인 페이지로 리다이렉션합니다.
2.  **OAuth 콜백**: Google 로그인 완료 후 백엔드의 `GET /api/auth/google/callback` 엔드포인트로 리다이렉션되며, `AuthGuard`와 `GoogleStrategy`가 사용자 프로필을 `req.user`에 담습니다.
3.  **사용자 검증/생성 (`AuthService`)**: `authService.validateOAuthUser()`는 `googleId` 등으로 기존 사용자를 조회하고, 없으면 이메일로 연동하거나 신규 사용자를 생성(닉네임 중복 처리 포함)한 후 `User` 엔티티를 반환합니다.
4.  **JWT 발급**: `authService.login(user)`은 `userId`가 포함된 `accessToken`과 `refreshToken`을 발급합니다.
5.  **쿠키 설정**: `AuthController`는 **`refreshToken`을 `httpOnly`, `secure`, `sameSite='none'` 속성이 적용된 보안 쿠키에 담아** 사용자 브라우저에 설정합니다. `accessToken`은 클라이언트 측에서 `Authorization` 헤더에 포함하여 사용합니다. 이후 프론트엔트로 최종 리다이렉션합니다.

### 2.3. 인증 상태 확인 및 유지

- **`GET /api/auth/me`**: `JwtAuthGuard`를 통해 쿠키의 `accessToken`을 검증하고, 성공 시 `req.user`에 토큰 페이로드(`userId`)를 담아 전달합니다.
- **토큰 재발급 (`POST /api/auth/refresh`)**: `refreshToken` 쿠키를 통해 새로운 `accessToken`을 발급받아 세션을 연장합니다.
- **로그아웃 (`POST /api/auth/logout`)**: `accessToken` 쿠키를 무효화(만료)시켜 세션을 종료합니다.

---

## 3. 프론트엔드 (FE)

### 3.1. 주요 컴포넌트 및 서비스

| 종류         | 이름           | 역할                                                                                                     |
| ------------ | -------------- | -------------------------------------------------------------------------------------------------------- |
| **Provider** | `AuthProvider` | 앱 로드 시 `authStore`의 `initialize` 액션을 트리거하여 초기 인증 상태를 확인하는 역할.                  |
| **스토어**   | `authStore`    | 인증 상태(`isAuthenticated`, `userId`, `user`)를 관리하는 `Zustand` 스토어.                              |
| **서비스**   | `UserService`  | `GET /api/auth/me` (인증된 사용자 정보 조회), `POST /api/auth/mock/login` (목업 로그인) API 호출을 담당. |
| **UI**       | `AuthButton`   | 로그인 버튼 UI.                                                                                          |

### 3.2. 상태 관리 아키텍처

- **`authStore` (Zustand)**: 인증 상태의 **중앙 저장소** 역할을 합니다. `isAuthenticated`, `userId`, `user`와 같은 핵심 인증 정보를 담고 있으며, `persist` 미들웨어를 통해 이 상태를 `localStorage`에 저장하여 페이지 새로고침 시에도 로그인 상태를 유지합니다. `window.addEventListener('storage')`를 통해 **다중 탭 간 인증 상태 동기화**를 지원합니다.
- **`AuthProvider`**: 앱의 최상위에서 `authStore`의 `initialize()` 액션을 호출하여, 앱 시작 시 `localStorage`의 상태를 복원하고 백엔드(`GET /api/auth/me`)를 통해 사용자 정보를 가져오는 과정을 조율합니다.

### 3.3. API 상호작용 흐름

1.  **OAuth 로그인 시작**: `AuthButton` 클릭 시 브라우저가 백엔드 OAuth 엔드포인트(`GET /api/auth/google`)로 **리다이렉션**됩니다.
2.  **초기 인증 상태 확인**: 앱 로드 시 `AuthProvider`가 `authStore.initialize()`를 호출하고, 내부적으로 `UserService.getMe()` (`GET /api/auth/me` 엔드포인트 호출)를 통해 인증된 사용자 정보를 가져옵니다. 성공 시 `authStore`의 상태를 업데이트하고 **글로벌 채팅 웹소켓에 연결**합니다.
3.  **로그아웃**: UI에서 `authStore.logout()` 액션을 호출하면, `HttpService.post('/api/auth/logout')` (`POST /api/auth/logout` 엔드포인트 호출)를 통해 백엔드 `accessToken` 쿠키를 무효화하고 `authStore`의 로컬 상태를 초기화합니다.
