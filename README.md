# BastionPay

## Summary (English)

BastionPay is an **educational financial service** built to show web application security design from start to finish. It connects to an Open Banking test bed (a bundled mock server, `mock-openbanking`, stands in for the real one) and keeps its own ledger-based virtual accounts. **There is no real deployment and no real money moves.** Everything runs locally.

**Features**
- Sign-up and login with JWT in HttpOnly cookies, plus email verification
- Open Banking account and balance lookup, virtual account issuance
- Ledger-based deposits, withdrawals and transfers, with member tiers (STANDARD / VIP / VVIP) that set per-transfer limits
- Security event logging (JSONL + DB), automatic account lockout, IP blocking, and a security dashboard
- Hooks for security monitoring automation (Graylog, Wazuh, n8n, pfSense), including a server-to-server API protected by an API key

**Stack:** Spring Boot 4.1, Java 21, Thymeleaf (server-side rendering), vanilla JS, MySQL 8, Flyway, Spring Security. The CSP forbids inline scripts and styles, and static assets are served locally.

**Repository layout**

| Path | Contents |
|---|---|
| `src/` | The BastionPay application |
| `mock-openbanking/` | Fake Open Banking server for training (port 8090). See its own README |
| `db/seed/` | Development and test seed data. See its README |
| `docs/security-events.md` | Security event, lockout and dashboard specification |
| `docker/`, `ops/` | MySQL compose file and log shipper config |
| `PRODUCT.md`, `checklist.md` | Product notes and implementation checklist (Korean) |

**Getting started:** copy `.env.example` to `.env` and fill in the values. Spring does not read `.env` by itself, so inject it through your IDE run configuration. Start MySQL with `docker/docker-compose.yml`, start `mock-openbanking`, then run `./gradlew bootRun`. Seed data is described in `db/seed/README.md`.

---

## 요약 (한국어)

BastionPay 는 웹 애플리케이션 보안 설계를 처음부터 끝까지 보여 주는 **교육용 금융 서비스**다. 금융결제원 오픈뱅킹 테스트베드(로컬에서는 `mock-openbanking` 가짜 서버)와 자체 원장 기반 가상계좌를 연동한다. 실제 배포와 실제 금융 거래는 없고 모든 구성요소를 로컬에서 구동한다.

- 회원가입·로그인(JWT HttpOnly 쿠키), 이메일 인증
- 오픈뱅킹 계좌·잔액 조회, 가상계좌 발급
- 원장 기반 입출금·이체, 회원 등급(STANDARD / VIP / VVIP)별 1회 이체 한도
- 보안 이벤트 로그(JSONL + DB), 로그인 실패 자동 잠금, IP 차단, 보안 대시보드
- 보안 관제 자동화 연동(Graylog, Wazuh, n8n, pfSense)과 서버 간 호출 API(API 키)

자세한 내용: [`PRODUCT.md`](PRODUCT.md), [`docs/security-events.md`](docs/security-events.md), [`mock-openbanking/README.md`](mock-openbanking/README.md), [`db/seed/README.md`](db/seed/README.md)
