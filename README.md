# Xin chào, mình là Huỳnh M. Đoàn (Geedie) 👋

**QA/QC Engineer · SDET · Sinh viên CNTT — ĐH Khoa học Tự nhiên, ĐHQG-HCM (HCMUS)**

Mình định hướng phát triển chuyên sâu trong mảng **Kiểm thử phần mềm (QA/QC)** và **Kỹ thuật đảm bảo chất lượng (SDET)** với nền tảng kỹ thuật hệ thống:

- **Shift-Left API QA & Automation**: Thiết kế quality gate đa tầng cho REST API — functional testing, contract testing (Pact), property-based/fuzz testing (Schemathesis), kiểm thử hiệu năng (JMeter, k6) và kiểm thử bảo mật (OWASP API Top 10).
- **AI-Driven Testing & Test Reliability**: Nghiên cứu đánh giá độ tin cậy, Semantic Oracle và chất lượng của test case sinh bởi AI/LLM (Khóa luận tốt nghiệp — DeepEval, Tree-sitter, Mutation Testing).
- **Data Quality & Full-stack Understanding**: Nền tảng vững về Backend (FastAPI, Express.js), Frontend (React/Next.js) và Data QA (dbt data-quality tests, SQL Server/DuckDB reconciliation) giúp phân tích root cause nhanh và viết test sát kiến trúc hệ thống.

---

## 🔄 Quy trình & Hệ sinh thái QA/QC (Shift-Left Quality Gates)

```mermaid
flowchart LR
    G1["1. Static & Unit (Ruff, ESLint, pytest, Vitest)"] --> G2["2. API & Contract (Playwright, Postman, Pact, Schemathesis)"]
    G2 --> G3["3. Security & Perf (OWASP API, JMeter, k6, SLO)"]
    G3 --> G4["4. AI & Data QA (DeepEval, Tree-sitter, dbt DQ Tests)"]
    G4 --> G5["5. CI/CD & Reporting (GitHub Actions, Docker, Allure, OTel)"]
```

---

## 📊 Phân bổ trọng tâm năng lực

```mermaid
pie showData
    title Phân bổ năng lực kỹ thuật & QA/QC (%)
    "API, E2E & Contract Testing" : 35
    "Security, Performance & AI Test Eval" : 25
    "Data Quality, Warehouse & BI" : 20
    "Backend & Frontend Development" : 15
    "CI/CD, Docker & Systems (C/C++)" : 5
```

---

## 🎯 Ma trận năng lực QA/QC & Mức độ thành thạo

| Lĩnh vực QA/QC | Mức độ trực quan | Công cụ & Kỹ thuật chính | Phạm vi áp dụng |
| :--- | :--- | :--- | :--- |
| **API & Contract Testing** | `█████████░ 90%` | Playwright API, Postman, Pact, Schemathesis, OpenAPI, Zod/Pydantic | REST API, Schema & Contract verification |
| **Test Automation (E2E / Unit / Integration)** | `█████████░ 90%` | Playwright, pytest, Vitest, Testing Library, Testcontainers | Web UI, Backend services, Regression suites |
| **AI-Driven Testing & Evaluation** | `████████░░ 85%` | DeepEval, Semantic Oracle, Tree-sitter AST, Mutation Testing (`mutmut`) | Đánh giá độ tin cậy test case sinh bởi AI/LLM |
| **API Security & Governance** | `████████░░ 80%` | OWASP API Security, JWT/Authz Testing, MCP Governance, Policy Guard | Kiểm thử lỗ hổng bảo mật & kiểm soát policy |
| **Performance & Load Testing** | `████████░░ 80%` | Apache JMeter (Load/Stress/Spike), k6, SLO Benchmarking | Đo lường thông lượng, độ trễ & tìm bottleneck |
| **Data Quality & Pipeline Testing** | `████████░░ 80%` | dbt data-quality tests, SQL Server/DuckDB reconciliation, Python profiling | Kiểm thử ETL/ELT, đối soát dữ liệu Data Warehouse |
| **CI/CD, Observability & Reporting** | `████████░░ 80%` | GitHub Actions, Docker/Compose, Allure Report, OpenTelemetry | Tự động hóa pipeline kiểm thử & truy vết lỗi |

---

## 🛠️ Tech Stack

### Kiểm thử phần mềm, QA & Bảo mật
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Apache JMeter](https://img.shields.io/badge/Apache%20JMeter-D22128?style=flat-square&logo=apachejmeter&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Pact](https://img.shields.io/badge/Pact%20(Contract%20Testing)-1D9C5A?style=flat-square)
![Schemathesis](https://img.shields.io/badge/Schemathesis-4B8BBE?style=flat-square)
![DeepEval](https://img.shields.io/badge/DeepEval-6366F1?style=flat-square)
![Allure Report](https://img.shields.io/badge/Allure%20Report-FF5722?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![OWASP API Security](https://img.shields.io/badge/OWASP%20API%20Security-000000?style=flat-square&logo=owasp&logoColor=white)

### Ngôn ngữ lập trình
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL%20(T--SQL)-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Bash/Shell](https://img.shields.io/badge/Bash%2FShell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

### Nền tảng Backend, Frontend & Dữ liệu (Hỗ trợ SDET / Data QA)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Mage AI](https://img.shields.io/badge/Mage%20AI-6A4DFF?style=flat-square)
![SSIS](https://img.shields.io/badge/SSIS-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

### Cơ sở dữ liệu & DevOps
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2596BE?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-D7FF64?style=flat-square&logo=ruff&logoColor=black)

---

## 🚀 Dự án nổi bật

| Dự án | Trọng tâm | Mô tả |
| :--- | :--- | :--- |
| [`api-guard-qa-suite`](https://github.com/Geedie/api-guard-qa-suite) | **Flagship API QA & Security** | Bộ công cụ Shift-Left API QA đa cổng tích hợp OWASP Security, Contract Testing (Pact), Performance (k6), OpenTelemetry & MCP Governance. |
| [`t-apit-evalbench`](https://github.com/Geedie/t-apit-evalbench) | **Flagship AI Test Eval** | Bộ benchmark đánh giá độ tin cậy đa chiều và Semantic Oracle cho REST API tests sinh bởi AI (FastAPI, pytest, Schemathesis, DeepEval, Tree-sitter, Docker). |

---

## 📫 Kết nối

- **GitHub**: [github.com/Geedie](https://github.com/Geedie)
<!-- Thêm Email hoặc LinkedIn tại đây khi cần:
- **Email**: your-email@example.com
- **LinkedIn**: https://linkedin.com/in/your-profile
-->
