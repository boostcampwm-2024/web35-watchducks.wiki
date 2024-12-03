## 🛠 기술 스택

| Category | Technologies |
|:--|:--|
| Infrastructure | ![NCP](https://img.shields.io/badge/Naver_Cloud-03C75A?style=flat-square&logo=naver&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white) |
| Backend | ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat-square&logo=typescript&logoColor=white) ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=flat-square&logo=node.js&logoColor=white) ![Fastify](https://img.shields.io/badge/fastify-%23000000.svg?style=flat-square&logo=fastify&logoColor=white) ![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=flat-square&logo=nestjs&logoColor=white) ![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=flat-square&logo=nginx&logoColor=white) |
| Frontend | ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB) ![React Query](https://img.shields.io/badge/React%20Query-FF4154?style=flat-square&logo=react%20query&logoColor=white) ![Zustand](https://img.shields.io/badge/zustand-%2320232a.svg?style=flat-square&logo=react&logoColor=%2361DAFB) ![ApexCharts](https://img.shields.io/badge/ApexCharts-%23F37626.svg?style=flat-square&logo=apache&logoColor=white) |
| Database | ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) ![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=flat-square&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=flat-square&logo=redis&logoColor=white) |
| Monitoring | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=flat-square&logo=grafana&logoColor=white) |
| Testing & Documentation | ![Jest](https://img.shields.io/badge/-jest-%23C21325?style=flat-square&logo=jest&logoColor=white) ![Artillery](https://img.shields.io/badge/Artillery-%23000000.svg?style=flat-square&logo=artillery&logoColor=white) ![Swagger](https://img.shields.io/badge/-Swagger-%23Clojure?style=flat-square&logo=swagger&logoColor=white) |
| CI/CD | ![GitHub Container Registry](https://img.shields.io/badge/GitHub%20Container%20Registry-%23121011.svg?style=flat-square&logo=github&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=flat-square&logo=githubactions&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=flat-square&logo=netlify&logoColor=#00C7B7) |
## 📃 프로젝트 설계

### 💡 아이디어

다른 모니터링 서비스는 매트릭, 로그 수집 에이전트를 서비스 서버에 설치하는 방법으로 데이터를 수집합니다. Watchducks는 에이전트 설치 혹은 코드의 수정 없이도
HTTP 요청 모니터링 서비스를 제공합니다.

#### 프록시 서버를 이용한 데이터 수집

- Watchducks는 클라이언트 서버에서 데이터를 직접 수집하지 않습니다.
- 자체 프록시 서버로 요청을 우회하여 프록시 서버 내부에서 HTTP 요청-응답에 대한 데이터를 수집합니다.

#### 네임서버 제공

- Watchducks 콘솔에서 프로젝트를 등록한 뒤 사용중인 DNS 호스팅 업체에서 간단한 설정만 마치면 서비스를 이용할 수 있어야합니다.
- 대부분의 DNS 호스팅업체는 네임서버를 변경할 수 있습니다. 프로젝트 등록 시 안내에 따라 도메인 네임서버를 Watchducks 네임서버로 변경하면 서비스 이용이 가능해야합니다.

#### 네임서버를 통한 요청 우회

- DNS 호스팅 업체에 Watchducks 네임서버를 등록했다면 클라이언트의 도메인은 더 이상 클라이언트 서버의 IP를 응답하지 않습니다. 대신, Watchducks 프록시서버의 IP를 응답합니다.
- DNS 전파가 완료되었다면 이후 도메인에 대한 모든 요청은 프록시서버로 우회됩니다.

### 📈 동작 원리 흐름도

<img src="https://github.com/user-attachments/assets/bcb7db30-087a-495f-bb74-3e59e75ca813" width="800" alt="WatchDucks Flow">

### 📈 시퀀스 다이어그램

<img src="https://github.com/user-attachments/assets/69c5444f-c4e0-4639-afb2-892e57170961" width="800" alt="WatchDucks Sequence Diagram">

#### 용어 설명

`🏛️ Client` : ‘WatchDucks‘서비스를 이용하는 고객이자 Provider Server의 소유자<br/>
`👨 User` : Client의 Provider Server에 요청을 보내는 사용자

#### 0. 사전 조건

- `Client`는 상용 DNS 서비스 (Cloudflare, Gabia 등)을 사용해야 합니다. 단, 네임서버 변경을 지원하는 호스팅 업체를 사용해야합니다.
- `Client`는 HTTPS 통신을 사용해야 하며, 반드시 **프로젝트 등록전 TLS 인증서를 발급받아야합니다.**

#### 1. Client의 프로젝트 등록 `(0)`

- `Client`의 서버 도메인네임과 IP, 메일 주소를 WatchDucks에 등록합니다. 
- 유효한 프로젝트 정보라면(도메인네임 중복이 없다면) 메일 주소로 WatchDucks의 네임서버 주소를 전송합니다.
- Client는 발급받은 네임서버를 사용할 도메인의 네임서버로 등록합니다. (기본 제공 네임서버`ex. ns1.gabia.co.kr`에서 와치덕스의 네임서버`ns1.watchducks-ns.site`로 변경)

#### 2. User가 Client에 서비스 요청

- `User`가 `Client`의 서비스를 사용하고자 해당 도메인네임으로 요청을 보내면, DNS는 매핑되어있는 NameServer에 DNS Query를 전송합니다. (UDP 통신) `(1)`, `(2)`
- WatchDucks의 `Name Server`는 등록되어 있는 도메인네임인지 확인하고, WatchDucks의 `Proxy Server` IP를 응답으로 전송합니다. `(3)`, `(4)`
- DNS는 `User`의 요청 도메인네임에 대해 `Proxy Server`의 IP를 전송합니다. `(5)`, `(6)`

#### 3. Proxy Server의 요청-응답 포워딩

1. `User`의 요청 헤더에서 Host값(요청 도메인네임)을 통해 매핑된 `Client` 서버 IP로 요청을 전달합니다. `(7)`, `(8)`
2. 응답받은 `Client`서버의 응답을 `User`에게 전달합니다. `(9)`, `(10)`
3. 이 과정에서 `요청 경로`, `응답 코드`, `응답 지연시간` 등의 로그를 수집하여 Clickhouse DB에 영속화합니다. `(9.1)`

#### 4. WatchDucks 콘솔

1. 대시보드에서 `Client` 서버들로부터 수집된 로그를 확인할 수 있습니다.
2. 다른 `Client`(캠퍼)들의 현황을 실시간으로 모니터링 가능합니다.

### 📈 아키텍처

<img src="https://github.com/user-attachments/assets/13c87406-c446-4688-978a-3dc3b5e23e7d" width="800" alt="WatchDucks Architecture">
