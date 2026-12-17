# 주요 기능 · BFF 연동

## 1. 백엔드 서비스 연동 (`lib/backend.ts` 외 `lib/*`)

`admin.front` 는 `Authorization: Bearer <ADMIN_ACCESS_TOKEN>` 을 클러스터 내부 서비스 주소로 전달하며, 각 백엔드 서비스가 `staff` realm JWKS 로 토큰을 재검증합니다.

| 도메인 | 모듈 (`lib/`) | 백엔드 / 대상 |
|---|---|---|
| 상품 · 옵션 · 정책 | `products.ts`, `policy.ts` | `product-api` (`/api/products/**`, `/policy`, `/options`, `/variants`) |
| 카테고리 | `backend.ts` | `product-api` (`/api/categories/**`) |
| 판매자 · 파트너 계정 · 검수 | `sellers.ts`, `partner-accounts.ts`, `submissions.ts` | `product-api` (`/api/sellers/**`, `/api/submissions/**`) |
| 리뷰 모더레이션 | `reviews.ts` | `product-api` (`/api/admin/reviews/**`) |
| 주문 · 배송 · 클레임 | `orders.ts`, `claims.ts` | `order-api` (`/api/orders/**`, `/api/orders/claims/**`) |
| 회원 · 등급 · 1:1 문의 | `member-grades.ts`, `inquiries.ts` | `auth-api` (`/api/admin/members/**`, `/member-grades/**`, `/inquiries/**`) |
| 이미지 업로드 | `upload.ts` | MinIO (`@aws-sdk/client-s3`) |

---

## 2. 운영자 사용자 설명서 (`docs/user-guide/`)

- [상품 관리 (product-management.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/product-management.md)
- [주문 관리 (order-management.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/order-management.md)
- [클레임 심사 (claim-review.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/claim-review.md)
- [회원 등급 관리 (member-grade-management.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/member-grade-management.md)
- [판매자 온보딩 (seller-onboarding.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/seller-onboarding.md)
- [상품 검수 (product-review.md)](https://github.com/lee-dohyun/admin.front/blob/main/docs/user-guide/product-review.md)
