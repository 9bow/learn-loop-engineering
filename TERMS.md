# 추가 용어

[terms.kr](https://terms.kr/llms.txt)에서 독립된 항목을 찾을 수 없는 용어를 정리합니다. 표의 한국어는 이 과정에서 제안하는 표현이며, 링크한 기관에서 승인한 번역을 뜻하지 않습니다.

Model Context Protocol(MCP)은 목록에 있는 "모델 컨텍스트 프로토콜"을 씁니다. 여기서 trace는 모델의 추론 과정(reasoning trace)과 구별되는 실행 추적 기록입니다.

| 영어 | 권장 한국어 | 정의 | 공식·원문 |
| --- | --- | --- | --- |
| Agent-to-Agent Protocol (A2A) | 에이전트 간 프로토콜 | 독립 에이전트가 능력을 알리고 태스크·상태·산출물을 교환하는 통신 계약. | [A2A Specification](https://a2a-protocol.org/latest/specification/) |
| Agent Skills | 에이전트 스킬 | 지침, 스크립트, 참조 자료를 묶어 특정 업무를 재사용 가능하게 만드는 작업 단위. | [Agent Skills Specification](https://agentskills.io/specification) |
| Evaluation Harness | 평가 하니스 | 모델·도구·환경·검증기·예산을 고정해 에이전트 실행을 재현 가능하게 평가하는 장치. | [SWE-bench](https://github.com/SWE-bench/SWE-bench) |
| Trace | 추적 기록 | 하나의 요청에서 생성된 모델·도구·하위 작업의 인과적 실행 기록. | [OpenTelemetry](https://opentelemetry.io/docs/) |
| Isolation | 격리 | 파일, 네트워크, 프로세스, 권한의 영향을 정한 경계 안에 제한하는 통제. | [OWASP Sandbox](https://owasp.org/www-community/controls/Sandbox) |
| Blast Radius | 영향 범위 | 오류나 악성 행동이 영향을 줄 수 있는 시스템 범위. | [Google SRE](https://sre.google/sre-book/handling-overload/) |
| Task-completion time horizon | 과제 완료 시간 지평선 | 에이전트의 예측 성공률이 정해진 수준에 이르는 지점의 사람 전문가 작업 시간. | [METR](https://metr.org/time-horizons/) |
| Span | 스팬 | 추적 기록에서 시작과 종료 시점이 있는 개별 작업 단위. | [OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/traces/) |
| Benchmark contamination | 벤치마크 오염 | 평가 문제나 풀이가 학습 데이터에 들어가 새 과제에 대한 수행 능력 측정을 어렵게 하는 현상. | [OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) |
| GEPA | GEPA 최적화기 | 평가 피드백과 실행 흔적을 사용해 프롬프트 후보를 개선하는 DSPy 최적화기. | [DSPy GEPA](https://dspy.ai/current/api/optimizers/GEPA/overview/) |
| Time to Live (TTL) | 유효 기간 | 캐시 항목이 재사용 가능한 기간. 프롬프트 캐시의 시작·갱신 규칙은 제공자 계약을 따른다. | [Anthropic prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) |
| Superstep | 슈퍼스텝 | 그래프에서 병렬 실행한 노드의 결과를 동기화하는 실행 단계. LangGraph 체크포인트의 기준 단위. | [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) |
