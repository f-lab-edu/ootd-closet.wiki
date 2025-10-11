# KAKAO Map API Rate Limit

[#이슈46](https://github.com/f-lab-edu/ootd-closet/issues/46)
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


## 해결 방안
> [!NOTE]
> 테스트 앱의 하루 100회 호출 제한은 **개발용(테스트용) 앱 키의 쿼터 제한 정책**

#### 1. 상용 앱 키 등록 및 쿼터 확장
- 추후 Kakao API를 이용한 소셜 로그인 기능도 구현할 예정이므로, `Kakao Developers` 콘솔에서 앱을 상용화 등록하여 일일 쿼터를 상향 신청합니다.
- 상용 앱 키 전환 시 기본 쿼터 (**30만 회/월, 3만회 회/일**)로 확장합니다.

#### 2. 캐싱(Cache) 적용
- 동일한 좌표 (`longitude`, `latitude`)로 반복 요청하는 경우, 캐싱 서버(Redis)를 두어 일정 시간 동안 응답을 재사용합니다.
- 이를 통해 동일 요청에 대한 중복 호출을 방지하고, API 호출 횟수를 줄여 쿼터 소모량을 최소화합니다.

#### 3. 개인, 글로벌 Rate Limit 설정
- 캐싱만으로는 모든 호출을 막을 수 없기 때문에, 전체 Rate Limit을 애플리케이션 레벨에서 걸어 일간, 월간 제한 설정
- 사용자당 API 초당 호출 수를 제한합니다.

#### 4. 서킷 브레이커(Circuit Breaker)
- Kakao API 장애 또는 Rate Limit 초과 시 서비스 전체가 중단되지 않도록, 서킷 브레이커 적용
- `Fallback` 로직 필요

<br>

## 캐싱 기반 최적화 설계
### 설계 배경
행정 위치 정보 API는 위도(latitude)와 경도(longitude)를 이용해 Kakao API를 호출합니다.
하지만 위도·경도를 그대로 캐싱하면, 미세한 좌표 차이마다 새로운 키가 생성되어
**메모리 낭비와 낮은 캐시 재사용률** 문제가 발생합니다.

이를 해결하기 위해 좌표를 일정 단위로 묶은 Grid(x, y) 형태로 변환해
같은 지역은 하나의 캐시로 관리하도록 최적화했습니다.

<br>

<div align="center">
  <img width="900" height="auto" alt="위치정보API" src="https://github.com/user-attachments/assets/e4cc2a23-5acc-4a8d-aa8f-cff807e7a44b" />
  <p>행정 위치 정보 API 명세</p>
</div>

<br>

### 구조 개요
- Kakao API 호출 전에 위도/경도를 `Grid(x, y)` 형태로 변환합니다.
- 변환된 `x, y` 좌표를 Redis 캐시 키로 사용합니다.
- 동일 지역의 요청은 캐시된 데이터를 재사용하며, 캐시가 없을 경우에만 Kakao API를 호출합니다.

<div align="center">
  <img width="900" height="auto" alt="location-cache-sequence" src="https://github.com/user-attachments/assets/dab50adc-bad6-468f-b682-d1f71daa5838" />
</div>

<br>

### 개선 사항
기존에는 사용자가 동일한 외부 API를 반복적으로 호출할 경우,   
**무분별한 요청으로 인해 외부 서비스 호출 제한(쿼터 초과)** 이 발생하는 문제가 있었습니다.

이를 해결하기 위해 **캐싱 전략**을 도입했습니다.   
예를 들어, 동일한 좌표로 반복 요청이 들어올 경우   
이미 캐싱된 데이터를 반환하도록 하여 불필요한 외부 API 호출을 줄였습니다.

추가로, 단순 좌표 단위 캐싱의 한계를 보완하기 위해   
API 파라미터로 전달된 위도, 경도 값을 **Grid 단위로 그룹화하여 캐싱**하도록 개선했습니다.   
즉, 동일한 지역 격자 내의 요청은 모두 동일한 캐시 데이터를 재활용하도록 하여   
**데이터 재활용률을 높이고 외부 API 호출량을 절감**했습니다.
