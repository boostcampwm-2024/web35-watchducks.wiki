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



### 📈 아키텍처

<img src="https://github.com/user-attachments/assets/13c87406-c446-4688-978a-3dc3b5e23e7d" width="800" alt="WatchDucks Architecture">
