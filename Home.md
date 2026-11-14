# 🚀 Auto-Docs Project v1.2.0-4-ge1d72ab (main) User Guide & Technical Specification

> **[Executive Summary]**: 본 프로젝트는 코드베이스와 Git 변경 사항을 AI(Gemma 4)가 자동으로 분석하여 사용자 매뉴얼 및 기술 명세서를 생성하고 배포하는 자동화된 문서화 엔진입니다. CLI 도구와 MCP(Model Context Protocol) 서버 모드를 모두 지원하여 개발자 경험을 극대화합니다.
> 
> * **Project Version**: `v1.2.0-4-ge1d72ab`
> * **Target Branch**: `main`
> * **Last Updated**: 2026-11-14 03:53:30 UTC / 2026-11-14 12:53:30 KST

## 🎯 1. Program Intent & Implementation Purpose (프로그램 의도 및 구현 목적)

- **Design Intent & Background Motivation (프로그램의 의도)**:
  - **문서화 드리프트(Documentation Drift) 해결**: 소프트웨어의 기능은 빠르게 변하지만, 수동 문서화는 개발 속도를 따라가지 못해 실제 코드와 문서 간의 불일치가 발생하는 고질적인 문제를 해결하고자 합니다.
  - **AI 기반 자동 분석**: 단순한 텍스트 생성을 넘어, LLM(Large Language Model)을 활용하여 코드의 논리적 구조와 변경된 의도를 파악하고 이를 기술적 맥락이 살아있는 문서로 변환합니다.
  - **MCP를 통한 지능형 도구화**: 개발 환경(Claude Desktop 등) 내에서 AI 에이전트가 직접 문서를 읽고 생성할 수 있도록 MCP 표준을 채택하여 워크플로우를 통합합니다.

- **Implementation Objectives & Goals (구현 목적)**:
  - **Zero-Touch Documentation**: Git Tag 생성 또는 CI/CD 파이프라인 실행 시 개입 없이 자동으로 최신 문서를 배포하는 것을 목표로 합니다.
  - **Deterministic Git Tracking**: 변경된 커밋 이력을 추적하여 문서에 반영함으로써 변경 사항의 이력을 명확히 합니다.
  - **다양한 배포 전략 지원**: GitHub Wiki로 직접 푸시하거나, 저장소 내 특정 경로(`docs/Home.md`)에 문서를 업데이트하는 유연한 배포 모드를 제공합니다.
  - **Target Audience**: DevOps 엔지니어, 오픈소스 컨트리뷰터, 기술 문서 작성 부담을 줄이고자 하는 팀 리드.

## 🚀 2. Implemented Features & Core Capabilities (구현 기능 명세)

- **Core Implemented Features (주요 구현 기능)**:
  - **Dual-Mode Execution**: 로컬 개발자를 위한 **CLI 모드**와 AI 에이전트와의 통신을 위한 **Stdio MCP 서버 모드**를 동시에 지원합니다.
  - **Multi-Language Support**: `ko`, `en`, `ja`, `zh` 등 다양한 언어로 문서 생성이 가능합니다.
  - **Intelligent RAG Engine**: 소스 코드와 기존 문서를 벡터화하여 검색 증강 생성(RAG) 기술을 적용, 문맥에 맞는 정확한 문서를 생성합니다.
  - **Flexible Deployment (Mode A/B)**:
    - **Mode A (Wiki Git)**: GitHub/GitLab Wiki 저장소로 직접 Push하여 관리합니다.
    - **Mode B (Repo Docs)**: 프로젝트 저장소 내의 특정 파일(`docs/Home.md`)을 업데이트합니다.

- **Feature Matrix & Supported Platforms**:

| 기능 | CLI Mode | MCP Server Mode | CI/CD (GitHub Actions) |
| :--- | :---: | :---: | :---: |
| 코드 분석 및 문서 생성 | ✅ | ✅ | ✅ |
| 다국어 지원 | ✅ | ✅ | ✅ |
| 자동 배포 (Wiki/Repo) | ✅ | ❌ | ✅ |
| AI 에이전트 연동 (Claude 등) | ❌ | ✅ | ❌ |

## 🏗️ 3. System Architecture & Workflow (시스템 아키텍처 및 워크플로우)

- **Architecture Diagram**:

```mermaid
graph TD
    subgraph "Trigger Layer"
        A[Git Tag/Push] --> B[GitHub Actions]
        C[Local Developer] --> D[CLI Command]
        E[AI Agent/Claude] --> F[MCP Server]
    end

    subgraph "Core Engine (auto-docs)"
        B & D & F --> G[Context Analyzer]
        G --> H[RAG Engine]
        H --> I[Gemma 4 AI Advisor]
    end

    subgraph "Output Layer"
        I --> J{Deploy Mode}
        J -->|Mode A| K[GitHub Wiki]
        J -->|Mode B| L[Repository /docs]
    end
```

- **Core Components**:
  - **`pkg/rag`**: 코드베이스의 의미적 이해를 돕기 위한 벡터 저장소 및 검색 엔진입니다.
  - **`pkg/advisor`**: Gemma 4 모델을 사용하여 분석된 데이터를 기술 문서 형식으로 정제합니다.
  - **`pkg/mcp`**: Model Context Protocol을 구현하여 외부 AI 클라이언트가 도구를 호출할 수 있게 합니다.
  - **`pkg/nvd` & `pkg/cwe`**: 보안 취약점(CVE/CWE) 맥락을 문서에 통합할 수 있는 데이터 파싱 기능을 제공합니다.

## ⚡ 4. Practical Usage & Scenarios (활용 및 사용 방법)

### 4.1. Prerequisites & Environment Setup
- **Runtime**: Go 1.24 이상
- **API Keys**: 
  - `GEMINI_API_KEY`: Google Gemini API 접근을 위해 필수
  - `GITHUB_TOKEN`: Wiki 또는 Repository 쓰기 권한을 위해 필요
- **Tools**: Docker (컨테이너 실행 시), Git

### 4.2. Environment Variables & Configurations

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GEMINI_API_KEY` | Yes | - | Google AI Studio에서 발급받은 API Key |
| `GITHUB_TOKEN` | Yes | - | GitHub Actions 또는 개인 액세스 토큰 (PAT) |
| `DOCS_LANGUAGE` | No | `ko` | 생성될 문서의 언어 (`ko`, `en`, `ja`, `zh`) |
| `DEPLOY_MODE` | No | `B` | `A`: Wiki 배포, `B`: Repo 내 docs 파일 업데이트 |
| `GEMINI_MODEL` | No | `gemma-4-26b-a4b-it` | 사용할 LLM 모델 식별자 |

### 4.3. Step-by-Step Usage Scenarios

#### **Scenario A: Local CLI Execution (로컬 CLI 실행)**
개발 중 변경 사항을 즉시 문서화하여 확인하고 싶을 때 사용합니다.
```bash
# 한국어로, Repository 모드(B)로 실행
go run main.go -lang ko -mode B

# 영어로, Wiki 모드(A)로 실행
go run main.go -lang en -mode A
```

#### **Scenario B: Stdio MCP Server Integration (MCP 서버 통합)**
Claude Desktop과 같은 MCP 호스트에서 AI가 직접 문서를 생성하도록 설정합니다.
1. MCP 설정 파일(`claude_desktop_config.json`)에 다음 추가:
```json
{
  "mcpServers": {
    "auto-docs": {
      "command": "go",
      "args": ["run", "/path/to/project/main.go", "--mcp-server"],
      "env": {
        "GEMINI_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

#### **Scenario C: Automated CI/CD Ops Pipeline (CI/CD 자동화)**
새로운 릴리스 태그가 생성될 때 자동으로 문서를 업데이트합니다.
- **Trigger**: `v*` 패턴의 Git Tag 생성 또는 `release` 이벤트 발생 시
- **Workflow**:
  1. `actions/checkout`을 통해 전체 히스토리 확보
  2. `auto-docs` 바이너리 빌드 및 설치
  3. `GEMINI_API_KEY` 및 `GITHUB_TOKEN`을 사용하여 문서 생성 및 배포 수행

## 🔍 5. Module & API/MCP Specification (상세 모듈 및 명세)

- **CLI Flags**:
  - `-lang [string]`: 문서화 언어 지정.
  - `-mode [A|B]`: 배포 대상 지정 (A: Wiki, B: Repository).
- **MCP Tools (Exposed to AI Agents)**:
  - `generate_docs`: 주어진 문맥을 바탕으로 문서를 생성하는 도구.
  - `analyze_codebase`: 코드 구조를 분석하여 요약본을 반환하는 도구.
- **Data Schemas**:
  - 모든 문서는 표준 Markdown 형식을 준수하며, 버전 정보와 생성 일시를 포함하는 메타데이터 헤더를 가집니다.

## 🔄 6. CI/CD & Automation Pipelines (CI/CD 파이프라인)

### **GitHub Actions (`.github/workflows/release-auto-docs.yml`)**
본 프로젝트의 핵심 자동화 엔진입니다.
- **Permissions**: `contents: write`, `issues: write` 권한을 사용하여 Wiki와 Repo에 접근합니다.
- **Environment**: `AUTO DOCS` 환경을 사용하여 보안 비밀(Secrets)을 관리합니다.
- **Steps**:
  1. **Checkout**: `fetch-depth: 0`을 사용하여 전체 커밋 히스토리를 가져와 변경 사항 분석 정밀도를 높입니다.
  2. **Setup Go**: 최신 Go 런타임 환경을 구축합니다.
  3. **Build Engine**: `mireu-workflow/auto-docs`에서 최신 소스를 클론하여 바이너리를 직접 빌드합니다.
  4. **Execution**: 설정된 `TARGET_LANG`과 `TARGET_MODE`에 따라 `auto-docs` 명령어를 실행합니다.

## 🛠️ 7. Troubleshooting & FAQ (문제 해결 및 FAQ)

> [!WARNING]
> **Wiki Push HTTP 403 Error**
> GitHub Actions에서 Wiki에 푸시할 때 403 에러가 발생한다면, `GITHUB_TOKEN`의 권한이 `contents: write`로 설정되어 있는지, 그리고 해당 저장소 설정에서 "Workflow permissions"가 "Read and write permissions"로 허용되어 있는지 확인하십시오.

> [!TIP]
> **문서 생성 품질 향상**
> 문서의 정확도를 높이려면 `pkg/rag`가 참조할 수 있도록 코드 내에 적절한 주석(Docstring)을 작성하는 것이 좋습니다. LLM은 주석과 코드 구조를 결합하여 더욱 풍부한 설명을 생성합니다.

- **Q: 특정 언어만 지원하나요?**
  - A: 현재 `ko`, `en`, `ja`, `zh`를 공식 지원하며, `DOCS_LANGUAGE` 환경 변수를 통해 조절 가능합니다.
- **Q: API 비용이 걱정됩니다.**
  - A: `GEMINI_MODEL` 설정을 통해 더 가벼운 모델을 사용하거나, 로컬 실행 시 횟수를 제한하여 관리할 수 있습니다.