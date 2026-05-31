# HASGame — CLAUDE.md

모바일 탑뷰 2D 핵앤슬래시. Godot 4 + Claude Code. 덧대기(Iterative) 개발.

## 디렉터리 구조

```
C:\dev\HASGame\
├── dev\            ← Claude Code 실행 위치 (Git 관리)
│   └── has-game\  ← Godot 프로젝트 루트
├── docs\           ← 설계 문서 (아래 참조 문서 위치)
├── temp\           ← 임시 파일 (커밋 금지)
└── vault\          ← Obsidian vault (Git 제외)
```

## 참조 문서

| 문서 | 경로 |
|---|---|
| 핵심 설계 원칙 (스탯 공식, DamageCalculator 등) | `C:\dev\HASGame\docs\design-principles.md` |
| 필수 구현 기법 (Hit Stop, Object Pool 등) | `C:\dev\HASGame\docs\implementation-techniques.md` |
| MVP 범위 + 개발 순서 + 프로젝트 구조 | `C:\dev\HASGame\docs\development-plan.md` |
| 초기 핸드오버 문서 | `C:\dev\HASGame\docs\handover.md` |

## 개발 환경

| 항목 | 경로 / 버전 |
|---|---|
| Godot | `C:\godot\Godot_v4.6.2-stable_win64.exe` (v4.6.2, Renderer: Mobile) |
| Python | 3.13.2 |
| Git | 2.53.0.windows.2 |
| Node.js | v24.14.1 / npm 11.11.0 |
| MCP (Godot) | `npx @coding-solo/godot-mcp` |

Godot가 PATH에 없음 — 실행 시 전체 경로 사용.

## 코딩 원칙

모든 코드 작업에 `/karpathy-guidelines` 스킬을 적용한다.

- 코딩 전 가정 명시. 불명확하면 질문.
- 요청한 것 이외 추가 금지. MVP 범위 밖 기능 제안 금지.
- 요청과 무관한 코드 수정 금지.
- 성공 기준 먼저 정의 후 진행.

## GDScript 컨벤션

- 타입 힌트 필수: `var hp: float = 100.0`
- 시스템 간 통신은 signal 우선
- 노드 참조는 `@onready var` 사용

## Obsidian Vault

경로: `C:\dev\HASGame\vault\` (플러그인: Dataview, Excalidraw, Claudian)

새 게임 시스템 구현 완료 또는 설계 결정 변경 시 즉시 vault 업데이트.

## 세션 메모리 (agentmemory)

세션 시작 시 `memory_recall`이 hook으로 자동 실행된다 (`.claude/settings.json`).  
세션 종료 전 `mcp__agentmemory__memory_save`로 주요 진행상황을 저장한다.

## Godot 스킬

Godot 관련 작업 시 `/godot` 스킬을 사용한다.  
위치: `C:\Users\shins\.claude\skills\godot\` (GDScript, 씬, 노드, 물리, UI, 셰이더 등 공식 문서 기반)

## 파일 정리 원칙

- 중간 작업 스크립트는 완성 후 삭제
- `temp/`는 임시 파일 전용, 커밋 금지
- 최종 필요 산출물만 남긴다
