# Batch 모듈, 서버 분리
> [!NOTE]
> 배치 모듈을 분리하고 서비스 애플리케이션 서버와 분리하게 된 배경
 
## 기존 서버 아키텍처와 비즈니스 로직의 문제점

<div align="center">
  <img width="600" height="auto" alt="기존아키텍처" src="https://github.com/user-attachments/assets/a6bc46af-5d1d-4970-a733-651873213436" />
  <p>옷장을 부탁해 Architecture</p>
</div>

기존에는 **단일 애플리케이션 내의 스케줄러를 이용해 날씨 정보를 조회하고 저장하는 배치 작업**을 수행되었습니다.   
이 구조는 다음과 같은 문제점들을 경험했습니다.
* **서버의 안정성 저해** : 배포 초기 메모리 부족 문제로 배치 작업과 동시에 서버에 예기치 않은 과부하가 걸리며 서버가 응답 불가능.
* **서비스 데이터 누락** : 서비스에 필요한 데이터가 누락되어 운영상의 문제 발생.
* **서버 자원 소모와 성능 저하** : 배치 작업으로 인해 서버의 CPU와 메모리 같은 자원을 소모하며 클라이언트의 요청 응답 속도 저하

<div align="center">
  <img width="400" height="auto" alt="Untitled diagram _ Mermaid Chart-2025-08-17-021634" src="https://github.com/user-attachments/assets/45d45d7f-d98f-4bde-88ec-c23f5ad7a3f0" />
  <p>배치 Flow</p>
  <br>

  <img width="600" height="auto" alt="Untitled diagram _ Mermaid Chart-2025-08-17-021658" src="https://github.com/user-attachments/assets/1aa388ac-3a8a-4e91-ada1-38281e13fa56" />
  <p>배치 sequence</p>
</div>

**서버의 상태와 관계없이 스케줄러는 서비스에 필요한 데이터를 항상 처리하고 저장**해야 할 필요성을 느꼈습니다. 이러한 문제를 해결하고 서버 안정성을 확보하기 위해 배치 애플리케이션을 분리하여 실행하는 방안을 고려하게 되었습니다.

## 배치 모듈을 멀티 모듈로 나눈 이유

<div align="center">
  <img width="600" height="auto" alt="multi-module-example" src="https://github.com/user-attachments/assets/cfab7df1-e40c-462a-98b3-ae1132cec3df" />
</div>

**단일 모듈의 한계**
* 서로 다른 프로젝트에서 공통된 코드가 사용된다면, 코드를 복붙해서 사용해야 한다.
* 여러 프로젝트에서 사용하기 위해 IDE, 인스턴스를 N개 실행해야 한다.
* 패키지끼리 의존성이 강해서 하나의 수정이 N개의 오류를 발생시킬 수 있다.

위의 그림처럼 `Member`라는 도메인이 `Member API`, `Member Batch` 프로젝트에서 모두 사용되고 있습니다. 만약 `Member` 도메인에 변경이 일어난다면, 모든 프로젝트에 수정 해주어야 합니다. **코드를 복붙해서 변경이 일어날 때마다 모두 변경을 해야한다면 휴먼 에러의 가능성이 높아지는 문제**가 있습니다.

결국 멀티 모듈을 적용해서 **다음과 같은 문제를 해결하고자 했습니다.**
* **중복 코드 제거** (`Domain` 모듈을 재사용)
* **여러 프로젝트를 모듈화해서 하나의 IDE를 이용해서 실행, 관리**
* 각각의 모듈과 패키지가 독립적인 역할을 해서 의존성이 낮아집니다.
* 한 가지 기능의 수정으로 모든 프로젝트를 빌드할 필요가 없어진다.

## 배치 서버 분리 후 생긴 문제점
```mermaid
sequenceDiagram
    participant Job
    participant Reader
    participant Processor
    participant Writer

    Note over Job,Writer: 배치 작업 시작

    Job->>Reader: 좌표 데이터 읽기 요청
    activate Reader
    Reader-->>Job: 청크 단위로 데이터 반환
    deactivate Reader

    loop 청크별 처리
        Job->>Processor: 데이터 청크 전달
        activate Processor
        Processor->>Processor: API 요청 (RestTemplate)
        Processor->>Processor: 결과 데이터 전처리
        Processor-->>Job: 전처리된 엔티티 반환
        deactivate Processor

        Job->>Writer: 엔티티 저장 요청 (Future)
        activate Writer
        Writer-->>Job: 저장 완료 (Future)
        deactivate Writer
    end

    Note over Job,Writer: 배치 작업 완료
```

Processor 단계에서 `RestTemplate` 을 이용하여 기상청 Open API 결과를 요청하고 반환 받습니다.   
00 시 요청이 몰리는 시간대에 Timeout 으로 인해서 예외가 발생하면서 **청크 단위의 트랜잭션이 롤백이 되는 문제점**이 있었습니다.

```mermaid
flowchart TD
    A[RestTemplate으로<br> OpenAPI 요청] --> B{요청 성공?}
    B -- "실패 (timeout 등)" --> C[청크 단위 트랜잭션 롤백]
    B -- "성공" --> D[성공 처리]
```

### 문제 정의 및 해결방안
기존 배치 로직은 총 1,600 개의 좌표 데이터를 처리하는 과정에서 00시에 요청이 몰려 **간헐적인 타임아웃**이 발생했습니다. 이로 인해 **청크 단위의 트랜잭션이 롤백**되는 문제가 있었습니다.

이를 해결하기 위해 API 호출에 재시도 로직을 적용하기로 결정했습니다. 재시도 로직을 `RestTemplate`에 직접 적용함으로써, 다른 서비스 요청에도 재시도 정책을 일관되게 적용할 수 있다고 판단했습니다.

### 재시도 로직 구현 방식 비교
재시도를 위해서 `@Retryable` 어노테이션을 API 호출 메소드에 설정을 해주었습니다. 동일한 스레드에서 작업을 처리하면 재시도 정책에 따라 처리하고 모두 실패 시 `@Recover` 작업까지 실행합니다.

문제점은 Batch에서 Async를 통해 별도의 스레드에 할당하며 발생했습니다.
|구현 방식|장점|단점|최종선택|
|:---|:---|:---|:---|
|`@Retryable` 어노테이션|`@Recover`를 통해 실패 시 후속 처리 로직을 쉽게 구현 가능 | `TaskExecutor`를 이용한 멀티 스레드 환경에서 재시도 정보가 올바르게 전파되지 않는 문제 발생 | ❌ |
|`RestTemplate` 인터셉터|`RestTemplate` 빈에 설정하여 모든 요청에 일관된 재시도 정책 적용|`Recover`와 같은 실패, Backoff 처리 로직 설정| ✅ |

> [!Caution]
> `@Retryable` **어노테이션이 멀티 스레드에서 작동하지 않는 이유**   
> Spring AOP를 기반으로 작동합니다. AOP는 프록시 객체를 생성하여 재시도 로직을 주입합니다. 이때, 멀티 스레드 환경에서 **새로운 스레드로 작업이 할당될 경우, 기존 스레드의 컨텍스트가 새로운 스레드로 전달되지 않아 재시도 로직이 작동하지 않습니다.**

<br>

### RestTemplate 인터셉터를 이용한 재시도
* 재시도 횟수 : 최대 3회 재시도
* 지연 정책 : `Backoff` 를 설정하여 재시도 간에 시간 지연을 두어 서버 부하를 줄였습니다.
* 실패 처리 : 모든 재시도가 실패할 경우, 배치(`Step`)에서 예외를 받아서, Skip 처리를 하였습니다. 이로써 **타임아웃으로 인한 청크 단위의 롤백을 방지했습니다.**

<br>

### 추가 개선점 및 고려사항
* 배치 인프라 자동화 : 현재 24시간 실행되는 배치 서버 대신, 필요할 때만 서버를 띄우고 작업 완료 후 종료하는 방식으로 전환하여 클라우드 환경에서 운영 비용을 절감
* `Item` 의 3단계로 구성하는과 `Tasklet`으로 구현하는 방식의 차이로 인한 장단점
* 트랜잭션 관리 : Batch에서 트랜잭션을 관리하는 방식에 대해서 더 알아보고 관리하는 방식에 대해서 학습
* 서킷 브레이커 도입

<br>

### 결론
`RestTemplate` 인터셉터에 재시도 로직을 적용함으로써, **타임아웃 시에 롤백되는 문제를 최소화했습니다**. 또한 모든 재시도 실패 시 해당 아이템을 `Skip` 처리하여 **청크 단위 롤백을 방지**하고 배치 작업의 안정성을 향상했습니다.

이러한 개선으로 40분 이상 소요되던 작업 시간을 10분 이내로 단축하고, 실패 시 재시도 처리와 skip 정책을 통해서 데이터 안정성을 향상시켰습니다.

**느낀점**
* **Spring Batch의 전체적인 프로세스 과정 경험**
* Item or Tasklet, 배치 스텝을 구성하기 위한 방법들의 차이점
* **배치의 트랜잭션 관리**에 대한 추가적인 학습의 필요성.
* 다양한 배치 작업이 필요하다면, 배치 작업이 필요한 만큼 서버를 계속 띄울 것인가에 대한 고려
