# Project2_Kmarket_Team3

# 🛒 Kmarket 프로젝트
BNK 부산은행 금융DT 아카데미 개발자 양성과정 팀 프로젝트  
전자상거래 웹 시스템 구축 프로젝트
컨셉 : 식물 판매 사이트_Green Garden

영상 : https://youtu.be/NSWUFVP9LXI?si=kr6QChDZJUoqbJuV

케이마켓피그마 : https://www.figma.com/design/amLy5z6BomEXjUgbAdnB8F/

3조피그마: [https://www.figma.com/board/6Jo7F300ovWIcDz6QiGuo4/3%EC%A1%B0_2%EC%B0%A8%EB%AF%B8%EB%8B%88%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8?node-id=0-1&t=rJgBD6yy6pGQASaU-1]

3조엑셀: https://docs.google.com/spreadsheets/d/19zL2yzpaBrGRmPTm4cGDgpbHTyGyVo3kn_RG8Y1trXk

---

## 📖 프로젝트 개요
**market 프로젝트**는 온라인 쇼핑몰 기능과 관리자 페이지를 통합적으로 구현한 웹 어플리케이션입니다.  

- 일반 사용자: 상품 조회, 장바구니, 주문, 마이페이지 기능 제공  
- 관리자: 상품, 회원, 주문, 쿠폰, 고객센터, 회사 정보 관리  

---

## 🙋‍♀️ 개인 기여 (My Contribution)
본 저장소는 팀 프로젝트를 개인 포트폴리오 용도로 정리한 것입니다.
아래는 저의 주요 기여 내용입니다.

### 🤝 협업 기여
- 팀원들의 원활한 소통과 프로젝트 진행 정리를 위한 환경 구축 
- 디자이너 역할과 프론트엔드 구현 간의 연결 역할 수행
- 기능 중심 개발 화면에 디자인을 적용하여 전체 서비스 완성도 향상

### 🔗 화면 연결 및 사용자 흐름 검증
- 모든 사용자 영역 페이지 간 `<a>` 태그 기반 화면 이동 연결 검증
- 화면 설계서 기준으로 실제 구현 화면의 링크 누락 및 오류 수정
- 사용자 주요 동선(메인 → 상품 → 장바구니 → 주문 → 마이페이지) 흐름 점검
- UI 구현 이후 최종 프론트엔드 통합 테스트 역할 수행

### 🎨 UI/UX & Frontend Design
- 마켓 웹사이트 디자인 레퍼런스 조사 및 전체 UI 컨셉 기획
- Figma 및 PPT 기반 화면 설계 자료 제작 후 팀 공유
- 프로젝트 로고 디자인 제작
- 회원(User) 영역 공통 Header / Footer 설계 및 구현
- 모든 회원 페이지에 공통 레이아웃 적용 및 UI 일관성 유지
- 기능 구현 완료된 화면에 대해 CSS 스타일링 및 UI 정제 작업

### 📊 Admin Dashboard
- 관리자 메인 화면 통계 영역 UI 설계
- 관리자 대시보드 통계 그래프 화면 구현

---
---

## 👥 팀원
- 팀장: 서현우
- 팀원: 박효빈, 이수연, 이종봉, 조지영, 한탁원

---

## 🎯 주요 요구사항
### 화면 설계
- 직관적이고 일관된 UI 제공  
- 색상/폰트 규칙 준수 및 반응형 지원  

### 데이터베이스
- ERD 작성 (상품, 회원, 주문, 쿠폰, Q&A 등 주요 엔티티)  
- 제약조건, 정규화, 성능 고려한 테이블 설계  
- 샘플 데이터로 초기 더미 데이터 입력  

### 기능 구현
- 회원가입 / 로그인  
- 상품목록 / 상품보기 / 장바구니 / 주문하기  
- 공지사항, FAQ, Q&A CRUD  
- 마이페이지 (주문내역, 포인트, 쿠폰, 리뷰)  
- 관리자 페이지 (상품, 회원, 주문, 쿠폰, 고객센터, 정책 관리)  

---

## 🏗️ 시스템 구성
### 1. 사용자 사이트 (User Website)
- 메인: 메인화면  
- 상품: 상품목록, 상품보기, 장바구니, 주문하기, 주문완료, 검색  
- 회원: 로그인, 회원가입, 아이디/비밀번호 찾기  
- 고객센터: 공지사항, FAQ, Q&A  
- 마이페이지: 주문내역, 포인트, 쿠폰, 리뷰, 문의내역, 나의설정  
- 회사소개: 회사 정보, 기업문화, 소식과 이야기, 채용, 미디어  
- 서비스정책: 구매/판매자 약관, 위치정보, 개인정보  

### 2. 관리자 사이트 (Admin System)
- 환경설정: 기본설정, 배너, 약관, 카테고리, 버전 관리  
- 상점관리: 상품목록, 매출현황  
- 회원관리: 회원목록, 포인트 관리  
- 상품관리: 상품현황, 상품등록  
- 주문관리: 주문현황, 배송현황  
- 쿠폰관리: 쿠폰목록, 발급현황  
- 고객센터: 공지사항, FAQ, Q&A 관리  
- 채용관리: 채용 공고 관리  

---

## ⚙️ 기술 스택
- **Frontend**: HTML5, CSS3, JavaScript, JSP  
- **Backend**: Java (Servlet/JSP), Spring Framework  
- **Database**: Oracle / MySQL  
- **Infra & Tools**: AWS, Jenkins, GitHub Actions (CI/CD)  
- **협업 툴**: Figma (UI/UX), GitHub (형상관리), Slack (커뮤니케이션), Notion (작업 관리)  

---

## 📂 디렉터리 구조
```plaintext
/kmarket
 ├── index.jsp                  # 메인화면
 │
 ├── product/                   # 상품 관련
 │    ├── list.jsp              # 상품목록
 │    ├── view.jsp              # 상품보기
 │    ├── cart.jsp              # 장바구니
 │    ├── order.jsp             # 주문하기
 │    ├── complete.jsp          # 주문완료
 │    └── search.jsp            # 상품검색
 │
 ├── member/                    # 회원 관련
 │    ├── login.jsp             # 로그인
 │    ├── join.jsp              # 회원가입 구분
 │    ├── signup.jsp            # 약관동의
 │    ├── register.jsp          # 일반회원가입
 │    ├── registerSeller.jsp    # 판매자회원가입
 │    └── find/                 # 아이디/비밀번호 찾기
 │         ├── userId.jsp
 │         ├── resultId.jsp
 │         ├── password.jsp
 │         └── changePassword.jsp
 │
 ├── cs/                        # 고객센터
 │    ├── index.jsp             # 고객센터 메인
 │    ├── notice/ (list/view)
 │    ├── faq/ (list/view)
 │    └── qna/ (list/view/write)
 │
 ├── my/                        # 마이페이지
 │    ├── home.jsp              # 메인
 │    ├── order.jsp             # 주문내역
 │    ├── point.jsp             # 포인트
 │    ├── coupon.jsp            # 쿠폰
 │    ├── review.jsp            # 리뷰
 │    ├── qna.jsp               # 문의내역
 │    └── info.jsp              # 나의 설정
 │
 ├── policy/                    # 서비스 정책
 │    ├── buyer.jsp             # 구매회원 약관
 │    ├── seller.jsp            # 판매회원 약관
 │    ├── finance.jsp           # 전자금융거래 약관
 │    ├── location.jsp          # 위치정보 이용 약관
 │    └── privacy.jsp           # 개인정보처리방침
 │
 ├── company/                   # 회사소개
 │    ├── index.jsp             # 회사소개 메인
 │    ├── culture.jsp           # 기업문화
 │    ├── story.jsp             # 소식과 이야기
 │    ├── recruit.jsp           # 채용
 │    └── media.jsp             # 미디어
 │
 └── admin/                     # 관리자
      ├── index.jsp             # 관리자 메인
      ├── config/ (basic/banner/policy/category/version)
      ├── shop/ (list/sales)
      ├── member/ (list/point)
      ├── product/ (list/register)
      ├── order/ (list/delivery)
      ├── coupon/ (list/issued)
      ├── cs/ (notice/faq/qna)
      └── recruit/ (list)
```


*원본 : [https://github.com/henu-1004/GreenGarden]
