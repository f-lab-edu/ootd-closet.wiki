# Domain Module 
기존 프로젝트를 멀티 모듈로 변경하는 과정에서, 가장 핵심적인 `도메인 엔티티`를 하나의 모듈에서 관리하고 **다른 모듈을 의존하지 않는 구조**를 가장 먼저 시도하였다.

성공적으로 도메인 모듈을 분리하고 고민이 들었다. 데이터베이스 테이블과 매핑하는 엔티티와 저장을 위한 `JPA Repository`를 같인 모듈에 두어야 하는가?

<img width="551" height="405" alt="closet-module-architecture drawio" src="https://github.com/user-attachments/assets/b0dbb37e-f617-4d11-abc6-96f35843188c" />
