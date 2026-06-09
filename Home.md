PaymentSystemProject는 커머스 환경에서의 주문, 결제, 포인트, 환불 흐름을 구현한 결제 시스템 백엔드 프로젝트입니다. 상품 조회부터 장바구니, 주문 생성, PortOne 결제 확정, 포인트 적립/사용, 환불 처리까지 실제 결제 서비스에서 필요한 주요 흐름을 구현했습니다.

각 기능을 단순히 동작하게 만드는 것에 그치지 않고, 주문과 결제 상태의 정합성, 재고 차감 및 복구, 포인트 거래 내역 관리, 웹훅 수신 처리 등 결제 도메인에서 발생할 수 있는 예외 상황을 고려하며 개발했습니다. 또한 도메인별 패키지 분리, DTO 기반 요청/응답 처리, 전역 예외 처리, JWT 인증, JPA 연관관계 설계를 통해 코드의 유지보수성과 확장성을 높이고자 했습니다.

---

✅ 사용 기술 및 개발 환경

- Java, Spring Boot

- IntelliJ

- Spring Data JPA, MySQL, H2

- Spring Security, JWT

- PortOne

- Docker, AWS EC2, AWS RDS, AWS ACM, AWS ALB, GitHub Actions

---

✅ 팀 컨벤션

- [Code Convention](https://github.com/kolyn092/PaymentSystemProject/wiki/1.-Code-Convention)
- [GitHub Rules](https://github.com/kolyn092/PaymentSystemProject/wiki/2.-GitHub-Rules)

---

✅ 개발 문서

- [플로우차트](https://github.com/kolyn092/PaymentSystemProject/wiki/3.-%ED%94%8C%EB%A1%9C%EC%9A%B0%EC%B0%A8%ED%8A%B8)
- [API 명세서](https://github.com/kolyn092/PaymentSystemProject/wiki/4.-API-%EB%AA%85%EC%84%B8%EC%84%9C)
- [ERD](https://github.com/kolyn092/PaymentSystemProject/wiki/5.-ERD)

---

✅ 트러블슈팅

- [AWS에서 무중단 배포를 고민하며 ASG Instance Refresh를 선택한 이유](https://github.com/kolyn092/PaymentSystemProject/wiki/6%E2%80%901.-%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-AWS%EC%97%90%EC%84%9C-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC%EB%A5%BC-%EA%B3%A0%EB%AF%BC%ED%95%98%EB%A9%B0-ASG-Instance-Refresh%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)
- [동시성 제어](https://github.com/kolyn092/PaymentSystemProject/wiki/6%E2%80%902.-%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4)
