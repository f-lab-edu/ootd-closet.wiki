# EC2 서버 사양으로 인한 문제와 해결

> [!NOTE]
> AWS 배포 후 생긴 문제점에 대해서 정리한 글입니다.   
> [배포 후 생긴 문제점과 원인 해결방법](https://github.com/jaewoo9797/TIL/blob/main/aws/2025-08-11-%EB%B0%B0%ED%8F%AC_%ED%9B%84_%EB%AC%B8%EC%A0%9C%ED%95%B4%EA%B2%B0.md)


이전 문제에 대한 글을 정리하면,   
- 서버가 응답 불가 문제를 스왑 메모리를 통해서 임시 방편으로 해결했습니다.
- 스왑 메모리를 과도하게 많이 사용했습니다. 이에 최소한으로 사용하도록 설정했습니다.
- 스왑 메모리도 결국 디스크 I/O 이기 때문에 근본적인 문제 해결이 부족했습니다.

이에 현재 **어떤 상황에서 문제가 발생하는지**와 **스케일 업을 위해 비용 계산**을 위한 문서입니다.   
<img width="2656" height="auto" alt="스왑 메모리 디스크 사용률" src="https://github.com/user-attachments/assets/8728987f-f830-4f8f-bec2-199c0b44d07b" />

## EC2 사양에 따른 비용 계산
프리티어의 T2.micro (1vCpu, 1GiB) 를 이용하여 무료로 서버를 운영할 수 있으나, 적은 메모리 스펙으로 인해 스왑 메모리를 많이 사용하는 문제가 있습니다. 아직 많은 요청이 발생하지 않지만, 이후 성능 테스트를 위해 많은 부하를 주게 될 예정입니다.

이후 성능을 위해서 스케일 업을 하게 될 경우를 위해 미리 사양에 따른 요금을 계산 해보려합니다.

### T2.small
T2.small 은 1vCPU, 2GiB 의 사양을 가지고 있습니다. 기존에 메모리 문제를 해결할 수 있습니다.
<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/8867dfb8-114c-4266-be11-7b11ccccc6fc" />

* 한 달 약 21 $ = 한화 20,000원
* 1년 or 3년 약정은 비용 할인이 큰 폭으로 되는 장점이 있습니다.
서버의 사양의 변경이 더 이상 이루어지지 않는다면 일정 기간 약정을 통해서 요금 할인을 받는게 좋을 것 같습니다. 하지만, 이후 어떻게 될지 모르기 때문에 필요에 따라 선택하기 위해서 결정 시기를 늦추었습니다.

### T2.medium
T2.medium 은 2vCPU, 4.0GiB 의 사양을 가지고 있습니다.

<img width="250" height="auto" alt="image" src="https://github.com/user-attachments/assets/f63c9dad-5959-49f4-a5c9-ccf3dbc3ec65" />

* 한 달 약 42 $ = 한화 50,000원
비용이 많이 늘어납니다. 선택 풀에서 제외했습니다.

### T3.small
T2.small 은 2vCPU, 2.0GiB 의 사양을 가지고 있습니다. 

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/dc4f7280-6ed2-4ecf-84e5-97f020a692a7" />

* 한 달 약 19 $ = 한화 20,000 이하
T2 버전의 small 보다 CPU 스펙이 더 좋으면서 비용 더 저렴합니다.

T2 버전과 T3 버전의 인스턴스의 차이점이 무엇인지 왜 비용은 더 저렴한지, Spring 서버를 띄우기에 어느 버전이 장점을 가지고 있는지 비교하여 선택하는게 좋을 것 같습니다.

## T2, T3 버전