# architect-agent

소프트웨어 아키텍처를 설계해 주는 오픈소스 에이전트입니다. 요구사항을 정리하고, 대안 2~3개를 비교하고, Mermaid 다이어그램과 ADR로 결과를 남깁니다.

## 구성
- `prompts/`: 시스템 프롬프트와 워크플로 (도구 중립)
- `templates/`: 요구사항, 대안 비교, 다이어그램, ADR 템플릿
- `adapters/kiro/`: Kiro CLI 설정 (읽기 위주, 쓰기는 `docs/architecture/**`만 허용)
- `examples/`: 입력과 기대 결과 체크리스트
- `ui/`: [hkaiservice](https://github.com/tkfka1/hkaiservice) 기반 UI 목업 (에이전트와 아직 연결되지 않음)

## 사용 (Kiro CLI)
[adapters/kiro/README.md](adapters/kiro/README.md)를 보세요.

## 개인정보와 보안
에이전트는 외부로 데이터를 보내지 않습니다. 웹 검색과 가져오기 도구만 네트워크를 쓰고, 호출할 때마다 승인을 받습니다.

## 상태
초안입니다. 아직 평가 자동화와 다른 도구 어댑터(Claude Code, Cursor)는 없습니다.

## 기여
[CONTRIBUTING.md](CONTRIBUTING.md)
