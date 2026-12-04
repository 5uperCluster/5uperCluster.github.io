# GITHUB 내부 저장소 유출 사건

### **사건 개요**

  2026년 5월 19일, GitHub는 직원 한 명의 기기에서 **악성 VS Code 확장 프로그램**이 설치된 것을 탐지하고 사고 대응에 착수했다. 다음 날 GitHub는 내부 저장소가 무단 접근을 당했다고 공개했고, 해커 그룹 TeamPCP가 사이버범죄 포럼에 GitHub 내부 저장소 약 4,000개의 접근 권한을 올리며 최소 5만 달러를 요구했다. GitHub는 공격자가 주장한 약 3,800개 저장소가 조사 결과와 방향성이 일치한다고 인정했다.

  GitHub는 유출이 GitHub 내부 저장소에 한정되며, 그 밖에 저장된 고객 데이터가 영향을 받았다는 증거는 아직 없다고 밝혔다. 다만 GitHub 서비스의 내부 소스코드가 유출되었으므로, 코드에서 새로운 취약점이 발견되면 GitHub를 쓰는 많은 개발자와 조직에 2차 피해가 갈 수 있다는 우려가 있다.

### **원인**

  이 사건의 근본 원인은 공급망 공격(supply chain attack)이다. 공급망 공격은 최종 목표를 직접 공격하는 대신, 목표가 신뢰하고 사용하는 도구나 소프트웨어를 먼저 감염시켜 우회적으로 침투하는 방식이다. 이번에는 개발자가 매일 쓰는 코드 편집기의 확장 프로그램이 그 통로가 되었다.

- 악성 확장의 정체: GitHub CISO가 밝힌 바에 따르면, 문제의 확장은 설치 수 약 220만 회의 인기 확장 Nx Console 18.95.0 버전이었다. 정상 기능은 그대로 두고, 실행 시 숨겨진 패키지를 내려받아 실행하도록 조작되어 있었다.
- 앞선 공격의 연쇄: 그 직전 TanStack 등 npm 패키지를 노린 공급망 공격("Mini Shai-Hulud" 캠페인)에서 유출된 자격 증명이 Nx Console의 악성 버전을 배포하는 데 사용되었다. 즉 한 번의 침해가 다른 침해로 이어진 **연쇄 공급망 공격**이다.
- 신뢰 모델의 취약점: 이 확장은 공식 마켓플레이스의 인증된 게시자가 배포한 것이었기 때문에, 일반적인 신뢰 기준으로는 악성임을 알기 어려웠다.

### **침해 발생 과정**

1. 5월 초, TanStack npm 공급망 공격으로 Nx Console 관리자의 GitHub 자격 증명이 유출되었다.
2. 5월 18일, 이 자격 증명으로 악성 버전 18.95.0이 VS Code 마켓플레이스에 게시되었다. 이 버전은 약 18분 동안만 올라와 있다가 제거되었다.
3. GitHub 직원이 이 악성 버전을 설치(또는 자동 업데이트)했다. 확장은 워크스페이스를 열 때 페이로드를 내려받아 실행하며, **GitHub·npm 토큰, AWS·GCP 키, SSH 개인 키** 등을 탈취하도록 설계되어 있었다.
4. 탈취된 자격 증명으로 공격자가 GitHub 내부 저장소에 접근해 약 3,800개를 외부로 빼냈다.

  이 과정에서 눈에 띄는 점은 공격자가 GitHub 서버를 직접 뚫지 않았다는 것이다. 개발자 한 명의 기기에서 훔친 자격 증명이 곧 내부 저장소의 열쇠였다.

### **대응**

- 탐지와 격리: GitHub는 5월 19일 침해를 탐지하고, 악성 확장을 마켓플레이스에서 제거한 뒤 감염된 기기를 격리했다.
- 시크릿 로테이션: 중요한 시크릿(비밀 값)을 **당일부터 야간에 걸쳐 교체(rotation)**했고, 영향도가 높은 자격 증명부터 우선 처리했다.
- 후속 조치: 로그 분석, 시크릿 교체 검증, 추가 활동 모니터링을 진행하고, 조사가 끝나면 **전체 보고서를 공개**하겠다고 밝혔다.
- 투명한 공개: 사건이 알려지고 약 5시간 만에 공격자 주장을 사실로 확인했고, 이후 CISO가 악성 확장의 이름과 근본 원인을 블로그에 공개했다.

### 미흡했던 부분

- 확장 프로그램 설치 통제: 커뮤니티에서는 GitHub 규모의 조직이 직원의 임의 확장 설치를 허용했거나, 새 버전이 즉시 자동 업데이트되도록 둔 점을 지적했다. 조직 단위의 **허용 목록(allowlist)**이나 업데이트 지연 정책이 있었다면 18분짜리 악성 버전을 피했을 수 있다.
- 개발자 기기의 과도한 접근 범위: 개발자 한 명의 기기에서 탈취한 자격 증명으로 수천 개의 내부 저장소에 접근할 수 있었다. 읽기 전용 접근이라도 범위가 넓으면 피해가 커진다.
- 피해 범위 파악의 어려움: 사건 초기에는 악성 버전의 설치 수가 28건 정도로 추정되었지만 이후 훨씬 많은 활성화가 관측되는 등, 영향 범위를 정확히 파악하기 어려웠다.
- 조사 결과 공개 지연: 내가 확인한 시점까지는 GitHub가 약속한 최종 보고서를 찾지 못했다. 공격자가 내부에서 구체적으로 무엇을 했는지는 아직 공개되지 않은 부분이 있다.

### 느낀 점

  이번 사건은 **개발 도구도 공격 표면**이라는 것을 보여주며, 공급망 보안의 중요성을 일깨워주었다. 보안 교육에서는 서버와 사용자 입력 검증을 주로 다루지만, 개발자가 매일 설치하는 확장 프로그램과 패키지가 같은 권한으로 내 기기에서 실행된다는 점은 쉽게 간과할 우려가 있다. 특히 인기 있고 인증된 게시자의 확장이라는 이유만으로 안전하다고 믿을 수 없다는 점이 인상적이었다.

  또한 Broken Access Control의 관점에서, 한 사람의 기기가 뚫렸을 때 피해가 어디까지 번지는지는 권한을 얼마나 세분화했는가에 달려 있다. 모든 저장소에 넓게 접근할 수 있는 권한은 편리하지만 한 번 뚫리면 치명적이다. 최소 권한 원칙, 짧은 수명의 토큰, 확장 프로그램 허용 목록 같은 기본적인 방어를 개발 환경에도 적용해야 한다고 생각한다.

---

참고문헌

- [https://news.hada.io/topic?id=29703](https://news.hada.io/topic?id=29703)
- [https://bleepingcomputer.com/news/security/github-confirms-breach-of-3-800-repos-via-malicious-vscode-extension](https://bleepingcomputer.com/news/security/github-confirms-breach-of-3-800-repos-via-malicious-vscode-extension)
- [https://www.bleepingcomputer.com/news/security/github-links-repo-breach-to-tanstack-npm-supply-chain-attack/](https://www.bleepingcomputer.com/news/security/github-links-repo-breach-to-tanstack-npm-supply-chain-attack/)
- [https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/](https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/)
- [https://www.helpnetsecurity.com/2026/05/21/github-grafana-breach-root-cause-nx-console/](https://www.helpnetsecurity.com/2026/05/21/github-grafana-breach-root-cause-nx-console/)
- [https://thehackernews.com/2026/05/github-internal-repositories-breached.html](https://thehackernews.com/2026/05/github-internal-repositories-breached.html)
- [https://cyberscoop.com/github-internal-repositories-vs-code-extension-](https://cyberscoop.com/github-internal-repositories-vs-code-extension-)