# KAKAO Map API Rate Limit

<div>
  <a href="https://developers.kakao.com/docs/latest/ko/getting-started/quota#free" target="_blank">
    Kakao 쿼터 제한
  </a>

  <img
    width="900"
    height="auto"
    alt="Kakao Too Many Requests"
    src="https://github.com/user-attachments/assets/7a96f9d0-2d0f-417f-93b8-a1b081190bc7"  />
</div>

<br>

> [!CAUTION]
> 테스트용 `Kakao Map API`를 이용해 **행정 구역 조회 기능**을 검증하던 중,  
> 하루 요청 횟수가 **100회로 제한**되어 있는 것을 확인했습니다.  
> **100회 이후 요청부터는** 모두 `429 Too Many Requests` 응답이 반환됩니다.

<br> 

### 🔍 테스트 개요
- `ExecutorService`를 사용하여 **100개의 동시 요청** 전송  
- **1~100번째 요청:** 정상 응답 (`200 OK`)  
- **101번째 요청 이후:** `429 Too Many Requests` 응답 발생 및 차단  
- **복구 시점:** 다음날 00시(쿼터 리셋 이후) 정상 응답으로 복구 확인  

<br>

### ⚙️ 원인
- 테스트 앱 키에는 **일일 100회 요청 제한(쿼터)** 이 적용됩니다.  
- 해당 제한은 카카오 개발자 콘솔에서 제공하는 **테스트용 앱 키**에 한정되며,  
  상용 앱 키 또는 제휴 신청을 통해 상향이 가능합니다.

<br>

<div align="center">
<img width="1300" height="auto" alt="Error Message" src="https://github.com/user-attachments/assets/dafb9ad1-6af7-45ac-b804-7c9067582b3f" />
</div>

---

