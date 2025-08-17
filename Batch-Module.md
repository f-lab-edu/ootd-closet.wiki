# Batch 모듈, 서버 분리
> [!NOTE]
> 배치 모듈을 분리하고 서비스 애플리케이션 서버와 분리하게 된 배경
 
## 기존 서버 아키텍처와 비즈니스 로직의 문제점
<img width="700" height="auto" alt="기존아키텍처" src="https://github.com/user-attachments/assets/a6bc46af-5d1d-4970-a733-651873213436" />

기존에는 단일 애플리케이션 내의 스케줄러를 이용해 날씨 정보를 조회하고 저장하는 배치 작업을 수행되었습니다.   
이 구조는 다음과 같은 문제점들을 경험했습니다.
* 서버의 안정성 저해 : 배포 초기 메모리 부족 문제로 배치 작업과 동시에 서버에 예기치 않은 과부하가 걸리며 서버가 응답 불가능.
* 서비스 데이터 누락 : 서비스에 필요한 데이터가 누락되어 운영상의 문제 발생.
* 서버 자원 소모와 성능 저하 : 배치 작업으로 인해 서버의 CPU와 메모리 같은 자원을 소모하며 클라이언트의 요청 응답 속도 저하

<div style="display: flex; justify-content: center; gap: 20px;">
<img width="400" height="auto" alt="Untitled diagram _ Mermaid Chart-2025-08-17-021634" src="https://github.com/user-attachments/assets/45d45d7f-d98f-4bde-88ec-c23f5ad7a3f0" />
<img width="600" height="auto" alt="Untitled diagram _ Mermaid Chart-2025-08-17-021658" src="https://github.com/user-attachments/assets/1aa388ac-3a8a-4e91-ada1-38281e13fa56" />
</div>



**서버의 상태와 관계없이 스케줄러는 서비스에 필요한 데이터를 항상 처리하고 저장**해야 할 필요성을 느꼈습니다. 이러한 문제를 해결하고 서버 안정성을 확보하기 위해 배치 애플리케이션을 분리하여 실행하는 방안을 고려하게 되었습니다.


