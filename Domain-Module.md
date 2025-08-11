# Domain Module 
기존 프로젝트를 멀티 모듈로 변경하는 과정에서, 가장 핵심적인 `도메인 엔티티`를 하나의 모듈에서 관리하고 **다른 모듈을 의존하지 않는 구조**를 가장 먼저 시도하였다.

성공적으로 도메인 모듈을 분리하고 고민이 들었다. 데이터베이스 테이블과 매핑하는 엔티티와 저장을 위한 `JPA Repository`를 같인 모듈에 두어야 하는가?

<img width="551" height="405" alt="closet-module-architecture drawio" src="https://github.com/user-attachments/assets/b0dbb37e-f617-4d11-abc6-96f35843188c" />
   
<br/>
  
## 모듈 위치
<div align="center">
  <img width="646" height="172" alt="moduel-위치 drawio" src="https://github.com/user-attachments/assets/75ec9ca5-f1e8-4880-90f8-a6501611cb42" />
</div>
   
<br />


`DIP`에 따라서 리포지터리 구현 클래스는 인프라스트럭처 영역에 위치시킵니다. 도메인 영역에는 리포지터리의 명세를 위한 인터페이스만 존재하고 구현에 대해서 알지 못하게 숨기는 이론에 충실한 구조다.

도메인 모듈에 JpaRepository를 상속 받아 위치시킨다면 `DIP` 원칙을 어기고 있다고 볼 수 있다. 왜냐하면 `DIP`에 따르면 `@Entity`, `@Table` 같은 것들은 구현 기술에 속하기 때문이다. 즉 **도메인이 인프라에 의존하고 있는 구조이다.**

<div align="center">
  <img width="781" height="491" alt="closet-module-architecture drawio (1)" src="https://github.com/user-attachments/assets/72f6e8d4-e4c0-4fbe-b911-edf560b9c648" />
</div>

특정 기술에 의존하지 않는 순수한 도메인 모듈을 극도로 추구하면 위와 같은 구조로 구현할것 같다. 이 구조를 가지면 구현 기술을 변경에 도메인이 받는 영향을 최소화 할 수 있다. (JPA -> MyBatis / RDS -> NoSQL etc..)

### 과도한 추상화의 함정
DIP를 적용하는 주된 이유는 저수준 구현 (`JpaDomainRepository`)이 변경되더라도 고수준 (`DomainRepository`)이 영향을 받지 않도록 하기 위함이다.

하지만 리포지터리와 도메인 구현 기술은 거의 바뀌지 않는다. (현업자에게 질문) 현업자들에게 질문한 결과 구현한 리포지터리 구현 기술을(`ORM`)을 다른 기술로 변경한 적이 거의 없고, RDMS를 사용하다 몽고 DB로 변경한 적도 없다고 했다. 이렇게 변경이 거의 없는 상황에서 변경을 미리 대비하는 것은 과하다고 생각합니다.

`DIP`를 완벽하게 지키면 좋겠지만, 개발 편의성과 실용성을 가져가면서 구조적인 유연함은 어느 정도 유지하는게 좋습니다. 복잡도를 높이지 않으면서 (즉 JPA를 사용) 기술에 따른 구현 제약이 낮다면 도메인 모듈에 위치시키는게 합리적인 판단이라고 생각합니다.