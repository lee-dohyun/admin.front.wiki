# 아키텍처 · 라우팅 · RBAC

## 1. 보안 경계 (`proxy.ts` + `lib/auth.ts` + `lib/menu.ts`)

`admin.posselect.com` 은 게이트웨이 `protected-hosts` 나 `optional-auth-hosts` 에 속하지 않습니다. 게이트웨이는 `X-User-*` 헤더를 제거하기만 하고 인증을 검사하지 않으므로, **`proxy.ts` 가 이 앱의 유일한 보안 경계**입니다.

```mermaid
flowchart LR
    Browser["관리자 브라우저"] -->|"/admin/*, /api/admin/*"| GW["Gateway (admin-front-api / admin-front)"]
    GW --> Proxy["proxy.ts (matcher: /admin/:path*, /api/admin/:path*)"]
    Proxy -->|"ADMIN_ACCESS_TOKEN JWKS 검증 (staff realm)"| Auth["lib/auth.ts"]
    Auth -->|"deny-by-default 규칙 매칭"| Menu["lib/menu.ts (resolveAccess / hasPermission)"]
    Menu -->|"Authorization: Bearer <staff_token>"| Backend["auth-api / product-api / order-api (내부 DNS)"]
```

- **Deny-by-default 인가**: `lib/menu.ts` (`adminMenus`)에 `href` 또는 `apiPrefixes` 가 등록되지 않은 `/admin/*`, `/api/admin/*` 경로는 모두 거부됩니다(`401`/`403` 또는 `/login` 리다이렉트).
- **`matcher` 범위 엄수**: `config.matcher` (`["/admin/:path*", "/api/admin/:path*"]`) 밖에 새 페이지·API를 두면 인증·인가 검사가 전혀 걸리지 않습니다.
- **서버 컴포넌트 이중 방어**: `components/auth/RequirePermission.tsx` 가 서버 컴포넌트 렌더링 시 권한을 재확인합니다.

---

## 2. 화면 및 API 라우트 맵 (`app/`)

### 관리자 화면 (`/admin/*`)
| 경로 | 기능 |
|---|---|
| `/admin/products`, `/new`, `/[id]/edit` | 상품 목록·등록·수정·옵션/변형·판매 정책 |
| `/admin/categories` | 채널별 카테고리 관리 |
| `/admin/orders`, `/[id]` | 주문 검색·상세·송장 등록·배송 완료·환불 |
| `/admin/orders/claims` | 취소/반품/교환 클레임 심사·교환 송장 |
| `/admin/members` | 회원 목록 조회·관리 |
| `/admin/member-grades` | 회원 등급 정책 및 회원별 등급 수동 조정/고정 |
| `/admin/sellers`, `/[id]` | 판매자 목록·상세·상태 전이·파트너 계정 연동 |
| `/admin/submissions`, `/[id]` | 파트너 상품 검수 승인·수정 요청 |
| `/admin/reviews` | 상품 리뷰 목록 및 노출/숨김 모더레이션 |
| `/admin/inquiries` | 1:1 고객 문의 조회 및 답변 |

### 자체 BFF 및 인증 라우트 (`app/api/`)
- **로그인/로그아웃**: `POST /api/login` (게이트웨이 IP 레이트리밋 적용), `POST /api/logout`
- **BFF 중계 (`/api/admin/**`)**: `products/*`, `categories/*`, `orders/*`, `members/*`, `member-grades/*`, `sellers/*`, `submissions/*`, `reviews/*`, `inquiries/*`, `upload` (`@aws-sdk/client-s3` MinIO 업로드)
