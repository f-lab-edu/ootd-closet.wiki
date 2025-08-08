# Domain Module 
기존 프로젝트를 멀티 모듈로 변경하는 과정에서, 가장 핵심적인 `도메인 엔티티`를 하나의 모듈에서 관리하고 **다른 모듈을 의존하지 않는 구조**를 가장 먼저 시도하였다.

성공적으로 도메인 모듈을 분리하고 고민이 들었다. 데이터베이스 테이블과 매핑하는 엔티티와 저장을 위한 `JPA Repository`를 같인 모듈에 두어야 하는가?

<img width="551" height="405" alt="closet-module-architecture drawio" src="https://github.com/user-attachments/assets/b0dbb37e-f617-4d11-abc6-96f35843188c" />

## 예상되는 문제점

모든 도메인의 Repository 메소드를 `closet-domain` 모듈이 가져간다.

내가 생각하기에는 이 도메인 모듈이 비즈니스 로직에 따라서 필요한 쿼리가 만들어지면서 이후에는 엄청 뚱뚱해진 모듈이 될 것으로 예상된다.

<img width="741" height="672" alt="도메인모듈에-쿼리메소드-비대" src="https://github.com/user-attachments/assets/21518e94-4029-43fc-89ca-32340e91dc7b" />

어떻게 해결하지..? 제일 먼저 생각나는 방법은 쿼리 메소드를 도메인 모듈에서는 만들지 않는다. 

CURD를 할 수 있는 JpaRepository 를 상속받기만 한다.
