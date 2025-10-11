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

### 1. 상용 앱 키 등록 및 쿼터 확장
- 추후 Kakao API를 이용한 소셜 로그인 기능도 구현할 예정이므로, `Kakao Developers` 콘솔에서 앱을 상용화 등록하여 일일 쿼터를 상향 신청합니다.
- 상용 앱 키 전환 시 기본 쿼터 (**30만 회/월, 3만회 회/일**)로 확장합니다.

### 2. 캐싱(Cache) 적용
- 동일한 좌표 (`longitude`, `latitude`)로 반복 요청하는 경우, 캐싱 서버(Redis)를 두어 일정 시간 동안 응답을 재사용합니다.
- 이를 통해 동일 요청에 대한 중복 호출을 방지하고, API 호출 횟수를 줄여 쿼터 소모량을 최소화합니다.

### 3. 개인, 글로벌 Rate Limit 설정
- 서버 전체 호출 API 횟수 제한.
- (고려중) 개인 유저별 횟수 제한을 어떻게 걸것인지, 어떤 효과가 기대되는지

### 4. 서킷 브레이커(Circuit Breaker)
- Kakao API 장애 또는 Rate Limit 초과 시 서비스 전체가 중단되지 않도록, 서킷 브레이커 적용
- `Fallback` 로직 필요

<br>

# 1. 캐싱 기반 최적화 설계
## 설계 배경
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

## 구조 개요
- Kakao API 호출 전에 위도/경도를 `Grid(x, y)` 형태로 변환합니다.
- 변환된 `x, y` 좌표를 Redis 캐시 키로 사용합니다.
- 동일 지역의 요청은 캐시된 데이터를 재사용하며, 캐시가 없을 경우에만 Kakao API를 호출합니다.

<div align="center">
  <img width="900" height="auto" alt="location-cache-sequence" src="https://github.com/user-attachments/assets/dab50adc-bad6-468f-b682-d1f71daa5838" />
  <p>Kakao API 호출 Sequence</p>
</div>

<br>

## 개선 사항
기존에는 사용자가 동일한 외부 API를 반복적으로 호출할 경우,   
**무분별한 요청으로 인해 외부 서비스 호출 제한(쿼터 초과)** 이 발생하는 문제가 있었습니다.

이를 해결하기 위해 **캐싱 전략**을 도입했습니다.   
예를 들어, 동일한 좌표로 반복 요청이 들어올 경우   
이미 캐싱된 데이터를 반환하도록 하여 불필요한 외부 API 호출을 줄였습니다.

추가로, 단순 좌표 단위 캐싱의 한계를 보완하기 위해   
API 파라미터로 전달된 위도, 경도 값을 **Grid 단위로 그룹화하여 캐싱**하도록 개선했습니다.   
즉, 동일한 지역 격자 내의 요청은 모두 동일한 캐시 데이터를 재활용하도록 하여   
**데이터 재활용률을 높이고 외부 API 호출량을 절감**했습니다.

<br>

# 2. Rate Limit을 통한 호출 제한
외부 API 호출 전에 Rate Limit을 사전 검사하여, 불필요한 요청을 차단하고 **시스템의 안정성과 회복력**(Resilience)을 강화하기 위한 설계입니다.

## 외부 API 호출 전 Rate Limit 사전 검사(Pre-check) 도입 이유

Kakao API는 일일 3만 건, 월 30만 건의 호출 제한(쿼터)이 존재합니다. (무료)   
요청량이 급증하거나 동일한 사용자가 반복 요청을 시도할 경우,   
쿼터를 초과해 **과금 발생** 또는 **API 차단**이 일어날 수 있습니다.

기존 방식은 외부 API 호출 이후에 Kakao 서버에서 `429 Too Many Requests` 응답을 받은 뒤   
이를 클라이언트에 그대로 전달하는 구조였습니다.   
하지만 이 접근은 다음과 같은 문제를 갖습니다.


### ⚠️ 기존 방식의 문제점
1. **불필요한 네트워크 비용 발생**
    - 이미 초과된 요청임에도 외부 API 호출을 하므로, 네트워크 I/O와 커넥션 풀이 불필요하게 점유합니다.
2. **재시도(Retry) 악순환**
    - `RestTemplate`이 오류 응답을 받은 경우, 내부 재시도 로직이 자동으로 재요청을 수행할 수 있습니다.
    - 횟수 제한으로 인한 에러는 재요청하더라도 동일한 오류가 반환될 가능성이 높습니다.
    - 즉, **실패 원인이 해결되지 않은 상태에서 반복적인 재시도가 발생하는 악순환**이 일어날 수 있습니다.
3. **응답 지연**
    - 외부 API 까지 호출 후 실패하므로, 사용자 입장에서는 불필요한 대기 시간이 늘어납니다.
4. **시스템 자원 낭비**
    - 스레드 풀, CPU가 외부 호출에 낭비되어 전체 서버 처리량(Throughput)이 저하될 수 있습니다.
    - 요청 결과를 즉시 반환해야 하므로, 해당 호출은 비동기 처리로 넘기기 어렵고 서버 자원을 지속적으로 소모합니다.

<br>

### 개선 방향 --Rate Limit 사전 검사 (Fail Fast 전략)
외부 API 호출 전에 Rate Limiter를 통해   
요청 가능 여부를 미리 검사하여, 제한이 초과된 경우 외부 네트워크를 타기 전에 즉시 차단합니다.
