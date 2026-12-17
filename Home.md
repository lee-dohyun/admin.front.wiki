# admin.front 위키

`admin.front`는 PosSelect 쇼핑몰의 **직원용 관리자 백오피스** Next.js(`16.4.5`) App Router BFF 애플리케이션입니다(`admin.posselect.com`).

## 핵심 역할

- **자체 인증 · RBAC 보안 경계**: 게이트웨이 `protected-hosts` 에 속하지 않으므로 `proxy.ts` 와 `lib/auth.ts`, `lib/menu.ts` 가 Keycloak `staff` realm(`ADMIN_ACCESS_TOKEN`) 검증과 deny-by-default RBAC/ABAC 를 전담합니다.
- **10개 백오피스 도메인 운영**: 상품/옵션/정책, 카테고리, 주문/배송/환불, 클레임 심사, 회원/등급, 판매자 온보딩, 상품 검수, 리뷰 모더레이션, 1:1 문의 답변, 이미지 업로드(S3/MinIO)

## 페이지

- [아키텍처 · 라우팅 · RBAC](Architecture-and-Routing) — `proxy.ts` 보안 경계, `lib/menu.ts` deny-by-default 권한 모델, `/admin/*` 화면 맵
- [주요 기능 · BFF 연동](Features-and-Integration) — `/api/admin/**` BFF 라우트, 백엔드 서비스 연동, 사용자 설명서 6종
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vitest/TypeScript/ESLint, `verify.sh`, `staff` realm 주의사항 및 CI/CD

## 관련 링크

- 도메인 표준 용어: [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
