# 로컬 개발 · 배포 가이드

## 1. 스택 및 명령어 (`package.json`)

- **스택**: Next.js `16.4.5`, React `^19.0.0`, Tailwind CSS `^4`, TypeScript `^5`, Vitest `^4.1.11`, `jose` (`^5.9.6`), `@aws-sdk/client-s3`, `papaparse`, `@posselect/ui`

```bash
npm run dev           # 로컬 개발 서버 (:3000)
npm run typecheck     # tsc --noEmit
npm run lint          # eslint .
npm run test          # vitest run
npm run build         # 프로덕션 빌드
```

푸시 전 `scripts/verify.sh` 가 타입체크·린트·테스트를 검증합니다.

---

## 2. 개발 및 배포 주의사항

1. **새 관리 메뉴/API 추가 시**: 화면과 `app/api/admin/**` 라우트 생성과 함께 **`lib/menu.ts` 에 `href` 및 `apiPrefixes` 권한 규칙을 등록**해야 `proxy.ts` 의 deny-by-default 차단에 걸리지 않습니다.
2. **NetworkPolicy**: `admin.front` 파드가 서버사이드에서 `product-api`, `order-api`, `auth-api` 로 직접 통신하므로 `~/msa/customer/networkpolicy.yaml` 허용 목록과 일치해야 합니다.
3. **`staff` realm 일관성**: `auth.api`, `product.api`, `order.api` 의 `staff` realm issuer 설정이 어긋나면 특정 도메인 관리 API만 `403` 이 발생합니다.
4. **CI/CD**: `main` push -> Docker Buildx -> Trivy CRITICAL 취약점 게이트 -> self-hosted runner(`k3s-home`)가 `deployment/admin-front -n customer` 배포.
