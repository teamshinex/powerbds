 
<div align="center">

<img src="https://github.com/teamshinex/powerbds/blob/main/powerbds.png?raw=true" alt="PowerBDS Logo" width="180">

# PowerBDS

**Bedrock Dedicated Server with plugin**

Bedrock Dedicated Server를 더 자유롭고 강력하게 구동하기 위한 오픈소스 프로젝트입니다.

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/4SkaEJ3ub8)

</div>

---

## 소개

**PowerBDS**는 Minecraft Bedrock Dedicated Server(BDS)를 기반으로 다양한 기능과 확장성을 제공하는 서버 구동기입니다.

기존 BDS의 구조를 유지하면서 네트워크 처리 및 서버 확장에 필요한 기능을 추가하여 더욱 자유로운 서버 환경을 구축할 수 있도록 설계되었습니다.

### 주요 기능

- **BDS 기반 구동** — 공식 Bedrock Dedicated Server 기반의 서버 실행 환경
- **MITM 중심 플러그인 설계** — BDS 기반 치곤 매우 빠른 업데이트 패치
- **Frida 사용** — BDS의 숨겨진 기능을 역공학 탐색해서 PowerBDS에 적용 가능
- **리소스팩 및 월드 지원** — 기존 BDS 환경과의 호환성 유지

---

## 설치 방법

### 1. 요구 사항

설치하기 전에 다음 환경을 준비해주세요.

- Windows OS
- Node.js

### 2. 저장소 다운로드

releases에서 원하는 버전의 PowerBDS를 다운로드 후 압축 해제하세요.

### 3. 의존성 설치

PowerBDS 경로로 명령 프롬프트를 열고 다음 명령어를 실행하세요.
```bash
npm i
```

이후 install.cmd를 실행해서 안내를 따라 typescript, bds를 설치하세요.

### 4. 서버 실행

start.cmd를 실행해서 서버를 열 수 있어요.
start.cmd를 우클릭하고 편집을 눌러 외부인이 어떻게 접속할 지 등을 정할 수 있어요.

---

## 설정

PowerBDS는 BDS의 기본 설정 파일인 `server.properties`를 활용합니다.

플레이어 제한, 게임 모드 등의 설정을 기존 BDS와 동일한 방식으로 관리할 수 있습니다.

서버 포트는 TCP+UDP 19132로 고정입니다.

설정 변경 후에는 서버를 재시작해야 적용되는 항목이 있을 수 있습니다.

---

## 커뮤니티

PowerBDS와 관련된 질문, 버그 제보, 개발 관련 논의는 ShineX Discord 커뮤니티에서 진행할 수 있습니다.

<div align="center">

### PowerBDS Discord

개발 소식과 업데이트를 가장 먼저 만나보세요.

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/4SkaEJ3ub8)

</div>

---

## 기여하기

버그 제보는 누구에게든 환영합니다.

PowerBDS 유지보수는 불가피하게 다른 샤인엑스 소속 유저가 맡을 예정입니다.

저 워터눕은 다른 프로젝트를 완수하면 언젠가 돌아오겠습니다.

---

## 라이선스

PowerBDS의 오픈소스 코드는 **MIT License**를 따릅니다.

단, 별도로 명시된 외부 구성 요소 및 종속성은 각자의 라이선스를 따릅니다.

---

<div align="center">

**PowerBDS**

*Built for a better Bedrock server experience.*

</div>
