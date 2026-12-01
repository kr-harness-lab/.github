<p align="center">
  <img src="./banner.svg" alt="kr-harness-lab — Claude Code 로 내 업무를 자동화하는 실습 모음" width="100%">
</p>

<p align="center">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude%20Code-2.x-d97757?style=flat-square">
  <img alt="Python" src="https://img.shields.io/badge/Python-uv-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-daily%20run-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="Language" src="https://img.shields.io/badge/%EC%96%B8%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4-555?style=flat-square">
</p>

## 여기는

**AI 에게 내 업무를 맡기는 실습**을 모아 두는 곳입니다.
「프롬프트 한 번」 에서 끝나지 않고, 맡긴 결과를 **검사하고 · 되돌리고 · 사람에게 넘기는 장치(하네스)** 까지 직접 만들어 봅니다.

```mermaid
flowchart LR
  A["claude -p<br/>한 번 부르기"] --> B{"검사<br/>check.py"}
  B -- 통과 --> C["다음 단계"]
  B -- 거부 --> D["이유를 붙여<br/>다시 쓰기"] --> A
  D -- 한도 초과 --> E["사람 차례<br/>exit 3"]
```

## 저장소

| 저장소 | 무엇이 있나 |
|---|---|
| [**harness-practice**](https://github.com/kr-harness-lab/harness-practice) | 차시별 실습 폴더와 세 프로젝트(블로그 · 가계부 · 여행 계획)의 작업 폴더. **fork 해서 시작합니다.** |

## 실습 흐름

| PART | 하는 일 | 실습 폴더 |
|---|---|---|
| **1 · 무엇을 맡길까** | 업무를 구간으로 나누고, 판단 기준을 문서 한 장으로 적습니다 | `part1/03` · `part1/04` |
| **2 · 어떻게 맡길까** | `claude -p` 형식 검증 · hook 으로 막기 · 검사와 평가 · runner 로 단계 잇기 | `part2/05` ~ `part2/08` |
| **3 · 끝까지 만들기** | 개인 블로그: 수집 → 작성 → 검사 → 승인(PR) → 매일 아침 자동 실행 | `projects/blog` |
| **4 · 넓혀 보기** | 가계부(skill · 중복 판단) · 여행 계획(subagent · constraint check) | `projects/ledger` · `projects/trip` |

## 시작하기

```bash
gh repo fork https://github.com/kr-harness-lab/harness-practice.git --clone
cd harness-practice
gh repo set-default <아이디>/harness-practice
```

자세한 순서는 [harness-practice 의 README](https://github.com/kr-harness-lab/harness-practice#readme) 에 있습니다.

> [!NOTE]
> fork 한 저장소는 **공개**입니다. 가계부 · 영수증 같은 개인 자료는 커밋하지 마세요.
> 커밋하기 전에 `git status` 로 올라갈 파일을 한 번 확인합니다.
