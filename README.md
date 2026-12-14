# Cloth Computer — 서버 (Spring Boot)

실제 착용 스타일 사진에서 착용 상품으로 바로 이어지는 의류 쇼핑몰 **Cloth Computer**의 API 서버입니다.
부천대학교 컴퓨터소프트웨어과 졸업작품 (2024.03 ~ 2024.12, 2인 팀)

> 📌 이 저장소는 2024년에 개발한 서버 코드를 2026년에 정리해 올린 것입니다.
> 개발 당시 서버 코드는 Git으로 관리하지 않아 커밋 기록이 업로드 시점부터 시작합니다.
> 화면(React) 저장소는 개발 당시 커밋 기록이 남아 있습니다 → [Kimkm03/Shopping](https://github.com/Kimkm03/Shopping)

## 팀 구성 · 역할

| 이름 | 역할 |
|---|---|
| 팀원 (팀장) | React 화면 설계 · 구성 |
| 김경모 | Spring Boot 서버 도메인 구현, 구현된 화면에 API 연결 (Axios), PortOne 결제 연동 |
| 공통 | DB 설계 (지도 교수님과 함께) |

## 기술 스택

| 구분 | 기술 |
|---|---|
| 서버 | Java 17, Spring Boot 3.2, Spring Data JPA, Spring Security |
| DB | MySQL |
| 결제 | PortOne API V2 |
| 화면 | React 18, React Router, Axios ([화면 저장소](https://github.com/Kimkm03/Shopping)) |

## 주요 기능 (API)

| 도메인 | 내용 |
|---|---|
| 회원 | 회원가입 · 로그인 · 정보 수정 · 탈퇴, 마이페이지 |
| 상품 | 신상품 · 인기상품 · 카테고리 · 검색, 관리자 상품 등록 · 할인가 · 노출 |
| 스타일 | 코디 등록 · 필터(성별 · 계절 · TPO · 색상), 코디 안의 상의 · 하의 상품 연결 |
| 장바구니 | 옵션(사이즈 · 색상)별 담기 · 수량 변경 |
| 주문 · 결제 | PortOne 결제 후 서버에서 결제 금액 조회 · 검증, 주문 상태 7단계 |
| 리뷰 · 문의 · 관심상품 | 별점 · 사진 리뷰, 문의 답변(대기 → 완료), 상품 · 스타일 관심 등록 |

## 프로젝트 구조

```
src/main/java/com/shop/shopping
├── controller/api   # REST API (회원 · 상품 · 스타일 · 장바구니 · 주문 · 리뷰 · 게시판 · 관심상품)
├── service          # 업무 로직, PortOne 결제 조회 (IamportService)
├── repository       # Spring Data JPA
├── model            # 엔티티 (Member · Product · Style · Cart · CartItem · Order · Review · Board · Wishlist)
├── dto
├── config           # CORS 설정
└── handler          # 전역 예외 처리
```

## ERD

테이블 9개 (DB 설계는 지도 교수님과 팀이 함께 진행)

![ERD](docs/erd.png)

## 화면

| 메인 | 스타일 코디 상세 (착용 상품 연결) |
|---|---|
| ![메인](docs/screens/Main.png) | ![스타일 코디 상세](docs/screens/stylecodidetail.png) |
| **상품 상세** | **장바구니** |
| ![상품 상세](docs/screens/product.png) | ![장바구니](docs/screens/Basket.png) |
| **마이페이지** | **관리자** |
| ![마이페이지](docs/screens/mypage.png) | ![관리자](docs/screens/Management.png) |

## 실행 방법

1. MySQL에 DB를 만든다.
2. 환경변수를 설정한다.

   | 이름 | 설명 |
   |---|---|
   | `DB_URL` | 예: `jdbc:mysql://localhost:3306/shopping` |
   | `DB_USERNAME` · `DB_PASSWORD` | MySQL 계정 |
   | `PORTONE_API_SECRET` | PortOne V2 API Secret (테스트용) |
   | `PORTONE_STORE_ID` | PortOne 상점 ID |

3. 서버를 실행한다. (`http://localhost:8000/shopping`)

   ```bash
   ./mvnw spring-boot:run
   ```

## 트러블슈팅

| 과제 | 해결 |
|---|---|
| 코디 하나에 상의 · 하의 두 상품 연결 | STYLE 테이블에 상품 번호 2개와 상 · 하의 사이즈 · 색상 칸을 두어 코디 상세에서 한 번에 조회 |
| 같은 상품도 옵션별로 장바구니에 담기 | CART(회원당 1개)와 CART_ITEM(상품 · 사이즈 · 색상 · 수량) 분리 |
| PortOne V2 자료 부족 (V1 예제와 구조가 달라 결제 후 처리 실패) | V2 공식 문서 기준으로 재구성: 화면 결제 요청 → paymentId 서버 전달 → 결제 조회 API로 금액 확인 → ORDERS 저장 |

## 아쉬운 점

- 결제 키를 코드에 직접 넣었었다 → 공개하면서 환경변수로 옮겼다
- 테스트 코드가 없다
- 서버 코드를 Git으로 관리하지 않아 변경 이력이 남지 않았다 → 이후 프로젝트에서는 처음부터 Git · PR로 관리했다
