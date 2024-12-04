# 왓치덕스 WatchDucks 🐥

<img width="1063" alt="image" src="https://github.com/user-attachments/assets/3845c953-5d2a-4c95-9610-14a67ce85d38">


## 🐥 "캠퍼들만을 위한, 설치가 필요 없는 트래픽 분석 플랫폼"

와치덕스 (WatchDucks)는 모니터링 한다는 의미의 Watch와 부스트 캠프의 마스코트 부덕(Duck)이의 합성어입니다.

**DNS 서비스와 네임서버**의 동작 원리에서 착안, **프록시 서버**를 도입하여 설치가 필요없는 트래픽 분석 서비스를 제공합니다.

자신의 프로젝트는 물론, 다양한 캠퍼들의 프로젝트 현황을 비교·분석할 수 있습니다. 또한, 기수별 프로젝트 현황을 제공해 부스트캠프의 역사를 기록합니다.

[🐣 Watchducks 사용가이드](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EC%82%AC%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C)
<span>&nbsp;&nbsp;&nbsp;&nbsp;</span>
[❓ FAQ](https://github.com/boostcampwm-2024/web35-watchducks/wiki/FAQ)

## 🔍 아키텍처 및 핵심 기능

### 📈 동작 원리 흐름도

<img src="https://github.com/user-attachments/assets/bcb7db30-087a-495f-bb74-3e59e75ca813" width="800" alt="WatchDucks Flow">

### 📈 시퀀스 다이어그램

<img src="https://github.com/user-attachments/assets/69c5444f-c4e0-4639-afb2-892e57170961" width="800" alt="WatchDucks Sequence Diagram">

#### 용어 설명

`🏛️ Client` : ‘WatchDucks‘서비스를 이용하는 고객이자 Provider Server의 소유자<br/>
`👨 User` : Client의 Provider Server에 요청을 보내는 사용자

<br>

[🔍 Watchducks의 동작을 더 알아보고 싶다면?](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%F0%9F%93%88-Watchducks-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%8F%99%EC%9E%91%ED%95%98%EB%82%98%3F)

<br>

## 🛠️ 기술적 도전 및 핵심 경험
| 배경 | 자세한 설명 바로가기 |
|------|----------|
| 기존에 존재하는 트래픽 분석 서비스는 별도의 설정 및 설치 과정이 필요하며, 서비스 서버의 리소스를 소비하는 경우도 있습니다. 또한, 코드 내부에 추적 스크립트가 삽입되어 코드 품질을 떨어뜨리기도 합니다. 이러한 불편을 해결하기 위해 WatchDucks는 네임 서버의 동작에서 착안해 설치가 필요 없는 트래픽 분석 시스템을 구상하였습니다. | [우리의 로그 시스템은 어떻게 구축해야할까?](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EC%9A%B0%EB%A6%AC%EC%9D%98-%EB%A1%9C%EA%B7%B8-%EC%8B%9C%EC%8A%A4%ED%85%9C%EC%9D%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EA%B5%AC%EC%B6%95%ED%95%B4%EC%95%BC%ED%95%A0%EA%B9%8C%3F) |
| 개발 환경 어떻게 세팅해야 할까? | [개발 환경 어떻게 세팅해야 할까?](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%84%B8%ED%8C%85%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C%3F) |
| 프론트 박사님의 개발일지 | [프론트 박사님의 개발일지](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%ED%94%84%EB%A1%A0%ED%8A%B8-%EB%B0%95%EC%82%AC%EB%8B%98%EC%9D%98-%EA%B0%9C%EB%B0%9C%EC%9D%BC%EC%A7%80) |
| 데이터베이스와 가까워지기 | [데이터베이스와 가까워지기](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EC%99%80-%EA%B0%80%EA%B9%8C%EC%9B%8C%EC%A7%80%EA%B8%B0) |
| 네임서버, 어떻게 만들어야 할까? | [네임서버, 어떻게 만들어야 할까?](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EB%84%A4%EC%9E%84%EC%84%9C%EB%B2%84,-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%A7%8C%EB%93%A4%EC%96%B4%EC%95%BC-%ED%95%A0%EA%B9%8C%3F) |
| 프록시 서버, 그거 어떻게 동작해야 하는데? | [프록시 서버, 그거 어떻게 동작해야 하는데?](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%ED%94%84%EB%A1%9D%EC%8B%9C-%EC%84%9C%EB%B2%84,-%EA%B7%B8%EA%B1%B0-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%8F%99%EC%9E%91%ED%95%B4%EC%95%BC-%ED%95%98%EB%8A%94%EB%8D%B0%3F) |
| 부하테스트와 성능 개선에 도전! | [부하테스트와 성능 개선에 도전!](https://github.com/boostcampwm-2024/web35-watchducks/wiki/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%99%80-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%EC%97%90-%EB%8F%84%EC%A0%84!) |
<br>
