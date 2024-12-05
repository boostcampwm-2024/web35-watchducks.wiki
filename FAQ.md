## :question: 항상 프록시 서버를 거쳐가는 것인가요? 왓치덕스의 프록시 서버가 꺼지면 어떡하나요?
:speech_balloon: 저희 네임서버는 백그라운드에서 프록시 서버 헬스체크를 수행합니다. 응답이 없다면, 기존 네임서버와 같이 DNS Query에 원본 서비스 제공자 서버의 IP를 응답합니다!

## :question: 응답 로그는 어떤 것을 수집하나요?
:speech_balloon: 프라이빗 서브넷에 위치한 ClickHouse에는 상태코드, 경로, 응답 소요 시간, 도메인, 사용자 IP만이 영속화됩니다. 민감한 정보는 수집하지 않으며, 헤더 수정 또한 발생하지 않습니다.

## :question: HTTPS는 어떻게 지원되나요?
:speech_balloon: 왓치덕스 네임서버 등록 후 DNS Propagation이 되면 (10분 소요), 왓치덕스 프록시 서버가 캠퍼 여러분의 도메인에 필요한 인증서를 추가로 발급받습니다. 결과적으로 사용자와 왓치덕스 사이에서, 왓치덕스와 캠퍼 사이에서 각각 HTTPS를 사용하게 됩니다.

## :question:왓치덕스 네임서버가 적용되었는지는 어떻게 확인하나요?
:speech_balloon: DNS 전파가 완료되면, dig 명령어로 확인할 수 있습니다! 아래 예시를 확인해주세요 :)
<img width="1624" alt="Screenshot 2024-12-04 at 10 53 17 PM" src="https://github.com/user-attachments/assets/50dae83e-1425-4e2a-a646-1ce1214a35ed">
