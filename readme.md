# AgentCon Seoul 2026

AgentCon Seoul에서 진행된 **CopperHead Snake AI Bot Tournament**에서 우승한 프로젝트입니다.

## Tournament Result

**1st Place** - CopperHead Snake AI Bot Tournament

## Project Structure

| Directory | Description |
|-----------|-------------|
| [tommy-bot](https://github.com/tommyjin2894/tommy-bot/tree/4fd45a70d180fbbc95de484e1c1a270c9090a5aa) | 우승 봇 - 5가지 전략 기반 적응형 AI |
| [copperhead-server](copperhead-server/) | CopperHead 게임 서버 (레퍼런스) |
| [copilot-cli-for-beginners](copilot-cli-for-beginners/) | GitHub Copilot CLI 워크숍 자료 |

## Winning Strategy

5가지 전략을 개발하고 내부 로컬 토너먼트(라운드 로빈)를 통해 최강 전략을 선별했습니다.

### V1-Aggressive (우승 전략)

로컬 토너먼트에서 전 전략 상대로 1등을 기록한 최종 본선 투입 전략입니다.

- 모든 음식을 극공격적으로 추적 (포도 base 4000, 사과 1500)
- 길이 우위 시 상대 머리에 정면충돌을 적극 유도 (score +5000)
- BFS flood fill로 막다른 길 진입만 회피하고, 나머지는 공격에 올인
- 15x15 좁은 맵에서 "먼저 먹고, 길이로 압도"하는 전략이 가장 효과적이었음

### Other Strategies

| 전략 | 설명 | 로컬 토너먼트 결과 |
|------|------|---------------------|
| V2-Defensive | 생존 최우선 + 꼬리 추적 | 오래 살지만 점수에서 밀림 |
| V3-Trapper | 상대를 벽/코너에 가두기 | 상대 의존적, 불안정 |
| V4-Cutoff | 상대-음식 사이 차단 | 안정적이지만 결정력 부족 |
| V5-Hybrid | 상황별 전략 자동 전환 | 범용적이나 V1 극공격에 밀림 |

## Tech Stack

- Python 3.9 / WebSocket (asyncio + websockets)
- BFS flood fill (생존 보장)
- A* style pathfinding (최적 경로 탐색)
- Opponent prediction (상대 이동 예측)

## Key Takeaways

- LLM 기반 에이전트는 동일 프롬프트에도 매번 다른 결과를 내므로, 가능한 많은 컨텍스트를 제공해야 한다
- Plan 모드를 활용한 전략 설계 후 구현하는 방식이 효과적
- 250ms 틱 내에 응답해야 하는 실시간 제약 하에서의 AI 설계 경험
