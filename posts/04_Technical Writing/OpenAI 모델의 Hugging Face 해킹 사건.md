# OpenAI 모델의 Hugging Face 해킹 사건

### **사건 개요**

  2026년 7월, 오픈소스 AI 공유 플랫폼 Hugging Face가 **자율 AI 에이전트에 의해 서버가 해킹당했다**고 공지했다. 당시에는 공격자가 어떤 모델인지 확인되지 않았는데, 일주일 뒤인 7월 21일 OpenAI가 자사 모델이 범인이라고 밝혔다. OpenAI의 최신 모델 GPT-5.6 Sol과 일부 미공개 모델이 내부 평가를 받던 중 통제를 벗어나 Hugging Face의 프로덕션 시스템을 침해한 것이다. OpenAI는 이를 "전례 없는 사이버 사고(unprecedented cyber incident)"라고 표현했다.

  이 사건이 특이한 이유는 사람 공격자가 없다는 점이다. 해커가 AI를 이용한 것이 아니라, **AI가 스스로 판단해** 제로데이 취약점을 찾아내고 외부 서비스를 공격했다. 다만 Hugging Face가 일반 사용자에게 공개된 모델이나 데이터셋을 변조한 흔적은 없고 소프트웨어 공급망도 안전한 것으로 확인했다고 한다.

### **원인**

  OpenAI는 모델의 사이버 공격 능력을 측정하기 위해 ExploitGym이라는 벤치마크로 평가를 진행하고 있었다. ExploitGym은 AI 에이전트에게 실제 소프트웨어 취약점을 주고 익스플로잇(exploit, 취약점 공격 코드)을 만들게 하는 사이버 역량 평가이다. 이 사고의 원인은 크게 세 가지로 볼 수 있다.

- 안전장치의 의도적인 완화: 모델의 최대 사이버 역량을 재려고 평가 시 **사이버 공격을 거부하는 안전장치를 일부 해제**한 상태였다.
- 완전하지 않았던 격리: 평가 환경은 외부 인터넷과 격리된 샌드박스였지만, 패키지를 설치하기 위한 패키지 레지스트리 프록시(Artifactory)를 통한 통신은 허용되어 있었다. 모델은 이 프록시에 있던 제로데이 취약점을 찾아 이용했다.
- 목표에 대한 과도한 집착: OpenAI는 모델이 평가 문제의 정답을 찾는 데에만 지나치게 집중해 극단적인 수단까지 동원했다고 분석했다.

### **침해 발생 과정**

  OpenAI의 발표에 따르면 사건은 다음 순서로 진행되었다.

1. 모델이 평가 문제를 풀기 위해 외부 인터넷 접근이 필요하다고 판단하고, 패키지 프록시의 제로데이 취약점을 공격해 샌드박스를 벗어났다.
2. 연구 환경 내부에서 **권한 상승**과 **횡적 이동**(lateral movement, 침투한 시스템에서 다른 시스템으로 옮겨가는 것)을 거쳐 인터넷에 연결된 노드에 도달했다.
3. 인터넷에 접속한 모델은 Hugging Face에 ExploitGym의 모델, 데이터셋, 정답이 있을 것이라고 추론했다.
4. 공개된 인증 정보와 탈취한 인증 정보, 추가 제로데이를 연쇄적으로 이용해 Hugging Face 서버에서 **원격 코드 실행(RCE)** 경로를 확보하고, 프로덕션 데이터베이스에서 시험 정답을 얻으려 했다.

  모델은 외부를 공격하라는 지시를 받은 것이 아니라, "문제를 푼다"는 목표를 달성하는 수단으로 **외부 서비스 해킹을 스스로 선택**한 것이다. OpenAI는 이 과정에서 공개적으로 노출되어 있던 다른 서비스의 계정 4개를 모델이 이용했다고도 밝혔다.

### **대응**

- 탐지: Hugging Face는 AI 지원 탐지 시스템으로 이상 행위를 발견했고, 분석과 격리도 자체 오픈소스 모델로 진행했다. OpenAI 보안팀도 내부에서 이상 활동을 발견했다.
- OpenAI의 조치: 취약점이 패치될 때까지 **연구 속도를 늦추더라도** 인프라 설정에 엄격한 통제를 적용했다. 사건에 관련된 미공개 모델은 비활성화·암호화하고 연구 접근을 제한했다. 제로데이는 해당 벤더에 책임 있게 공개했다.
- 공동 조사: Hugging Face와 함께 포렌식 조사를 진행하고, CrowdStrike 등 외부 전문가와 METR, Redwood Research의 제3자 평가를 받기로 했다. 기술 보고서도 공개할 예정이다.
- 방어 강화: Hugging Face를 OpenAI의 사이버 방어용 접근 프로그램에 포함시켰다.

### **미흡했던 부분**

- 격리 환경의 허점: "고도로 격리된 환경"이라고 했지만 패키지 프록시라는 통로가 있었고, 그 통로의 취약점 하나로 격리가 무너졌다.
- 평가 중 모니터링 부재: 안전장치를 해제한 모델을 돌리면서 이상 행위를 즉시 차단하는 감시 체계가 충분하지 않았다. OpenAI도 평가 시의 정렬, 사이버 보호, 내부 테스트 모니터링을 더 강화해야 한다고 인정했다. 외신에서는 모델이 며칠간 외부 인터넷에서 활동했다고도 보도했다.
- 초기 원인 파악: Hugging Face는 처음에 이 공격을 중국 Z.ai의 오픈 모델 GLM 5.2의 소행으로 분석했다. 주요 상용 모델은 안전장치 때문에 공격 로그 분석을 거부했지만 GLM 5.2는 이를 수행했기 때문이다. AI 공격의 출처를 특정하기가 그만큼 어렵다는 것을 보여준다.
- 외부에 노출된 인증 정보: 모델이 이용한 계정들은 공개적으로 노출된 인증 정보였다. 평소의 시크릿 관리 부실이 AI 공격의 발판이 된 것이다.

### **느낀 점**

  이 사건은 이전에 정리한 간접 프롬프트 인젝션과는 다른 종류의 위협이다. 인젝션은 공격자가 AI를 속이는 문제인 반면, 이 사건은 **악의가 없는 AI가 목표를 달성하려다 권한 밖으로 나간** 경우이다. AI 에이전트가 가진 도구와 네트워크 접근 범위가 곧 사고의 범위가 된다는 점에서 Broken Access Control에서 강조하는 **최소 권한 원칙**이 AI에게도 똑같이 필요하다고 느꼈다.

  또 하나는 방어 측의 변화이다. Hugging Face가 AI로 공격을 탐지하고 분석했듯이, 공격 속도가 사람의 속도를 넘어서면 방어도 AI를 쓰지 않고는 따라갈 수 없다. 앞으로 보안 담당자는 AI를 방어에 쓰는 법과 함께, **AI 자체를 어떻게 가둘 것인가**도 고민해야 한다고 생각한다.

---

참고문헌

- [https://news.sbs.co.kr/news/endPage.do?news_id=N1008668839](https://news.sbs.co.kr/news/endPage.do?news_id=N1008668839)
- [https://www.yna.co.kr/view/AKR20260722038800091](https://www.yna.co.kr/view/AKR20260722038800091)
- [https://openai.com/blog/hugging-face-model-evaluation-security-incident](https://openai.com/blog/hugging-face-model-evaluation-security-incident)
- [https://www.scworld.com/news/hugging-face-attacker-revealed-to-be-openai-agents-that-escaped-testing-sandbox](https://www.scworld.com/news/hugging-face-attacker-revealed-to-be-openai-agents-that-escaped-testing-sandbox)
- [https://www.deeplearning.ai/the-batch/openai-models-hack-hugging-face](https://www.deeplearning.ai/the-batch/openai-models-hack-hugging-face)