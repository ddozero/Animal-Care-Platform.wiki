<img width="998" height="341" alt="image" src="https://github.com/user-attachments/assets/5ecae5f9-e23f-41ac-afb0-c55948f461f7" />


![메인페이지 (2)](https://github.com/user-attachments/assets/b3415aad-6e08-4da3-bc16-d72fb8f74fda)



## 🐾 '당신에게 가는 길' 기획 의도

- 2022년 기준 전국에서 약 13만 마리의 유기동물이 발생하여 보호시설은 수용 한계와 비용 증가로 어려움을 겪음
- 대부분의 보호시설은 사설 및 개인 운영으로 이루어져 체계적인 관리가 어려움 
- 봉사, 입양, 기부 서비스가 분산되어 제공되고 있어 이용자의 접근성도 낮음

이를 해결하기 위해 **유기동물 통합 관리 플랫폼 '당신에게 다시가는 길'** 은 <br>
**봉사부터 입양, 기부, 보호시설 관리를 통합하여 제공하는 플랫폼**으로 <br>
**보호시설에서는 효율적인 운영과 홍보**를 할 수 있고,<br>
**사용자에게는 편리한 서비스 이용을 지원**하는 프로젝트를 기획하였습니다.<br>
<br>

## 주요 진행 과정
- 공공기관 SI프로젝트에서 표준으로 채택되고 있는 **전자정부 표준 프레임워크를 고려**하여 **Spring Framework + MyBatis + MySQL 기반 기술** 시스템 구축
- 아이템 기획안, 벤치마킹 리서치, 총 사이트맵, 용어 해설집, 유스케이스, 플로우차트 등 **사전 기획 및 문서화 작업을 체계적으로 진행**
- 백엔드와 프론트엔드 개발을 분리한 **RESTful API 기반의 개발을 진행**했으며, **Postman을 활용해 백엔드 API 테스트 및 검증 수행**
- **Pull Request 중심의 코드 리뷰 방식으로 Git 기반 협업** 진행
<br>

## 세부 작업 내용 
📆 **작업 기간** 
- 사전 기획 및 문서화 작업 구축 : 2025.06.02 - 2025.06.11
- DB스키마 및 ERD 구조 설계 : 2025.06.14 - 2025.06.15
- 스토리보드 작성 : 2025.06.16
- 프로젝트 생성 및 GitHub 연동 : 2025.06.17
- 개발 기능 구현 : 2025.06.18 - 2025.07.04 <br>

🧑‍🤝‍🧑 **개발 인원** : 4명

✋ **담당 역할** <br>
- 전반적인 기능 구성 및 DB 설계 기획(팀원 공동 기여)
- 스토리보드 및 세부 페이지 UI구현
- 사용자(봉사,고객지원) / 보호시설(보호시설 정보) / 관리자(지원사업(백엔드)) 기능 구현

:file_folder: **폴더 및 파일 구조** <br>
```
care [final-project-care dev]
└── src
    ├── main
    │   ├── java
    │   │   └── com.animal.api
    │   │       ├── admin / animal / auth / board / ...
    │   │       ├── support
    │   │       │   ├── controller
    │   │       │   ├── mapper
    │   │       │   ├── model
    │   │       │   └── service
    │   │       └── volunteers
    │   ├── resources
    │   │   ├── sql-mapper
    │   │   │   ├── admin / animal / auth / ...
    │   │   ├── application.properties
    │   │   ├── db.properties
    │   │   └── mybatis-config.xml
    │   └── webapp
    │       ├── WEB-INF
    │       │   ├── classes
    │       │   ├── spring
    │       │   └── views
    │       │       ├── admin / common / management
    │       │       └── user
    │       │           ├── animal / auth / board / donation / ...
    │       │           ├── support
    │       │           │   ├── noticeContent.jsp
    │       │           │   └── noticeList.jsp
    │       │           └── volunteers
    │       ├── web.xml
    │       └── index.jsp
    └── pom.xml

```