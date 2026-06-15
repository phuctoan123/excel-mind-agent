# ExcelMind Agent — Tài Liệu Dự Án Chi Tiết

> **Phiên bản:** 1.0.0 | **Ngày:** 2025 | **Trạng thái:** Đang phát triển

---

## 1. Giới Thiệu Dự Án

### 1.1 Tổng Quan

**ExcelMind Agent** là một AI Agent thông minh được thiết kế để tự động hóa toàn bộ quy trình phân tích dữ liệu từ file Excel — từ việc đọc hiểu dữ liệu thô, khám phá insights ẩn, cho đến sinh báo cáo chuyên nghiệp hoàn chỉnh bằng tiếng Việt.

Thay vì người dùng phải thao tác thủ công với pivot table, viết công thức phức tạp hay tự vẽ biểu đồ, ExcelMind Agent xử lý toàn bộ pipeline phân tích một cách tự động và thông minh — chỉ cần upload file và đặt câu hỏi.

### 1.2 Vấn Đề Đang Giải Quyết

| Vấn đề hiện tại | Giải pháp ExcelMind Agent |
|-----------------|--------------------------|
| Phân tích Excel thủ công tốn nhiều giờ | Tự động hóa toàn bộ pipeline trong vài phút |
| Cần kỹ năng Excel/Python nâng cao | Giao tiếp bằng ngôn ngữ tự nhiên tiếng Việt |
| Báo cáo không nhất quán, thiếu chuyên nghiệp | Sinh báo cáo chuẩn hóa, có biểu đồ & khuyến nghị |
| Khó phát hiện anomalies và patterns ẩn | Agent chủ động khám phá và highlight insights |
| Không có khả năng tương tác và hỏi đáp | Chat tương tác real-time về dữ liệu |

---

## 2. Mục Tiêu & Giá Trị

### 2.1 Mục Tiêu Chính

1. **Đọc & Hiểu Dữ Liệu** — Xử lý file Excel đa sheet, dữ liệu thô, nhiều định dạng khác nhau.
2. **Phân Tích Tự Động** — Agent tự quyết định phương pháp phân tích phù hợp với từng loại dữ liệu.
3. **Sinh Báo Cáo Chuyên Nghiệp** — Output đầy đủ: text + biểu đồ + bảng tóm tắt + khuyến nghị.
4. **Hỗ Trợ Tương Tác** — Chat Q&A về dữ liệu bằng tiếng Việt theo thời gian thực.

### 2.2 Giá Trị Mang Lại

- **Tiết kiệm thời gian:** Giảm 80–90% thời gian phân tích thủ công.
- **Dân chủ hóa dữ liệu:** Người không biết code vẫn có thể phân tích dữ liệu phức tạp.
- **Nhất quán & Chuẩn hóa:** Báo cáo theo template chuẩn, giảm sai sót human error.
- **Insights sâu hơn:** AI phát hiện patterns mà con người dễ bỏ sót.
- **Ngôn ngữ Việt:** Phù hợp hoàn toàn với người dùng Việt Nam.

### 2.3 Đối Tượng Người Dùng

- **Business Analyst / Data Analyst** cần tăng tốc quy trình báo cáo.
- **Kế toán / Tài chính** xử lý báo cáo định kỳ từ Excel.
- **Quản lý / Lãnh đạo** muốn hiểu nhanh dữ liệu mà không cần phân tích thủ công.
- **SMEs** không có đội Data nhưng cần phân tích kinh doanh.

---

## 3. Tính Năng Chính

### 3.1 Core Features (Phải có)

| # | Tính năng | Mô tả |
|---|-----------|-------|
| F01 | **Upload & Parse Excel** | Đọc .xlsx/.xls, nhiều sheet, detect kiểu dữ liệu tự động |
| F02 | **Data Profiling** | Thống kê mô tả, phát hiện missing values, outliers, data types |
| F03 | **Tự động phân tích** | Agent chọn phương pháp: trend, correlation, phân phối, so sánh |
| F04 | **Sinh biểu đồ** | Bar, line, pie, scatter, heatmap tự động theo ngữ cảnh |
| F05 | **Sinh báo cáo PDF/DOCX** | Báo cáo hoàn chỉnh với narrative, bảng, biểu đồ, khuyến nghị |
| F06 | **Chat tương tác** | Hỏi đáp bằng tiếng Việt về dữ liệu, drill-down theo yêu cầu |
| F07 | **Tóm tắt executive** | Summary ngắn gọn cho lãnh đạo: KPIs, highlights, actions |

### 3.2 Nice-to-Have Features (Phát triển thêm)

| # | Tính năng | Mô tả |
|---|-----------|-------|
| N01 | **So sánh nhiều file** | Upload nhiều Excel, so sánh cross-period hoặc cross-department |
| N02 | **Template báo cáo** | Cho phép user tùy chỉnh template theo brand |
| N03 | **Phân tích dự báo** | Time-series forecasting đơn giản (trend projection) |
| N04 | **Export đa định dạng** | Xuất ra PowerPoint, Google Sheets |
| N05 | **Lịch sử phân tích** | Lưu trữ và so sánh các lần phân tích trước |
| N06 | **Scheduled Reports** | Tự động chạy báo cáo theo lịch định kỳ |
| N07 | **Multi-language** | Hỗ trợ thêm tiếng Anh ngoài tiếng Việt |

---

## 4. Kiến Trúc Hệ Thống

### 4.1 Tổng Quan Kiến Trúc

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND LAYER                           │
│                    Streamlit Web App (MVP)                       │
│         Upload Excel │ Chat Interface │ Report Viewer           │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP / WebSocket
┌──────────────────────────▼──────────────────────────────────────┐
│                        API LAYER                                │
│                   FastAPI Backend Service                        │
│    /upload  │  /analyze  │  /chat  │  /report  │  /export      │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                      AGENT LAYER                                │
│              LangGraph / CrewAI Orchestrator                     │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Data Reader │  │  Analyst     │  │  Report Writer       │   │
│  │   Agent     │  │   Agent      │  │     Agent            │   │
│  └─────────────┘  └──────────────┘  └──────────────────────┘   │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │  Chart Gen  │  │  Insight     │  │  Chat/Q&A            │   │
│  │   Agent     │  │  Extractor   │  │     Agent            │   │
│  └─────────────┘  └──────────────┘  └──────────────────────┘   │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌─────────────┬────────────▼──────────────┬────────────────────────┐
│   LLM LAYER │     DATA LAYER            │    OUTPUT LAYER         │
│  Groq API   │  pandas / polars          │  Plotly / Matplotlib    │
│  Claude 3.5 │  openpyxl / xlrd          │  WeasyPrint / python-   │
│  GPT-4o     │  File Storage             │  docx + Jinja2          │
└─────────────┴───────────────────────────┴─────────────────────────┘
```

### 4.2 Agent Workflow Chi Tiết

```
[User Upload Excel]
        │
        ▼
[1. Data Ingestion Agent]
   • Đọc file Excel (openpyxl/xlrd)
   • Detect sheets, columns, data types
   • Tạo data profile summary
        │
        ▼
[2. Data Analysis Agent]
   • Thống kê mô tả (mean, median, std, %)
   • Phát hiện outliers, missing values
   • Tìm correlations, trends, patterns
   • Phân loại insight theo mức độ quan trọng
        │
        ▼
[3. Visualization Agent]
   • Chọn chart type phù hợp với dữ liệu
   • Sinh biểu đồ với Plotly/Matplotlib
   • Export images chất lượng cao
        │
        ▼
[4. Insight Extractor Agent]
   • LLM tổng hợp findings thành narrative
   • Viết key insights bằng tiếng Việt
   • Đưa ra khuyến nghị actionable
        │
        ▼
[5. Report Writer Agent]
   • Render báo cáo qua Jinja2 template
   • Export PDF (WeasyPrint) / DOCX (python-docx)
   • Đính kèm biểu đồ và bảng tóm tắt
        │
        ▼
[Output: Báo cáo hoàn chỉnh + Chat Interface]
```

### 4.3 Chat Interaction Flow

```
[User hỏi bằng tiếng Việt]
        │
        ▼
[Intent Parser] → Phân loại: filter / drill-down / explain / compare
        │
        ▼
[Context Retriever] → Load data context từ session
        │
        ▼
[LLM + Tool Calling] → Gọi pandas tools để query dữ liệu
        │
        ▼
[Response Generator] → Trả lời + sinh chart nếu cần
        │
        ▼
[User nhận kết quả]
```

---

## 5. Tech Stack Chi Tiết

### 5.1 Backend & API

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| Web Framework | **FastAPI** | REST API, async, WebSocket cho chat |
| Server | **Uvicorn** | ASGI server hiệu năng cao |
| Task Queue | **Celery + Redis** | Xử lý phân tích nặng bất đồng bộ |
| File Storage | **Local / S3** | Lưu trữ file Excel upload và báo cáo |

### 5.2 AI Agent

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| Agent Framework | **LangGraph** (primary) | Orchestrate multi-agent workflow với state graph |
| Alternative | **CrewAI** | Nếu cần role-based agent đơn giản hơn |
| LLM (Primary) | **Groq API** (Llama 3.1 70B) | Tốc độ nhanh, chi phí thấp |
| LLM (Quality) | **Claude 3.5 Sonnet** | Phân tích sâu, viết narrative chất lượng cao |
| LLM (Fallback) | **GPT-4o** | Backup và so sánh kết quả |
| Prompt Management | **LangChain** | Template prompts, chain management |

### 5.3 Data Processing

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| Data Manipulation | **pandas** | Xử lý DataFrame, pivot, groupby |
| High Performance | **polars** | Xử lý file Excel lớn (>100MB) |
| Excel Reading | **openpyxl / xlrd** | Đọc .xlsx và .xls |
| Statistics | **scipy / numpy** | Tính toán thống kê nâng cao |
| Anomaly Detection | **scikit-learn** | Phát hiện outliers (IsolationForest) |

### 5.4 Visualization

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| Interactive Charts | **Plotly** | Charts tương tác cho web UI |
| Static Charts | **Matplotlib / Seaborn** | Export images cho PDF/DOCX |
| Chart Types | Bar, Line, Pie, Scatter, Heatmap, Histogram | Đa dạng theo ngữ cảnh dữ liệu |

### 5.5 Report Generation

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| PDF Export | **WeasyPrint** | Render HTML → PDF chất lượng cao |
| Word Export | **python-docx** | Tạo file .docx có cấu trúc |
| Templating | **Jinja2** | Template HTML/DOCX linh hoạt |
| PDF Alternative | **ReportLab** | Tùy chọn khi cần layout phức tạp |

### 5.6 Frontend

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| MVP UI | **Streamlit** | Prototype nhanh, dễ deploy |
| Future UI | **React + Vite** | Sản phẩm production đầy đủ |
| API Client | **httpx / requests** | Gọi backend API |

### 5.7 Infrastructure & DevOps

| Component | Technology | Mục đích |
|-----------|-----------|----------|
| Container | **Docker + Docker Compose** | Đóng gói và deploy nhất quán |
| Environment | **python-dotenv** | Quản lý config và API keys |
| Testing | **pytest + pytest-asyncio** | Unit & integration tests |
| Linting | **ruff + black** | Code quality |
| CI/CD | **GitHub Actions** | Tự động test và deploy |

---

## 6. Kế Hoạch Phát Triển Theo Phase

### Phase 1 — MVP (4–6 tuần)

**Mục tiêu:** Chứng minh giá trị cốt lõi với tính năng cơ bản.

| Tuần | Task | Output |
|------|------|--------|
| 1 | Setup project, FastAPI skeleton, Docker | Repo, CI pipeline |
| 2 | Excel parser, Data profiling module | Đọc được Excel đa sheet |
| 3 | LLM integration (Groq/Claude), basic analysis agent | Agent phân tích cơ bản |
| 4 | Chart generation (Plotly/Matplotlib) | Sinh biểu đồ tự động |
| 5 | Report template + PDF export | Xuất báo cáo PDF |
| 6 | Streamlit UI, tích hợp end-to-end, testing | Demo hoạt động |

**Deliverables Phase 1:**
- Upload Excel → nhận báo cáo PDF trong < 2 phút
- Biểu đồ tự động (top 3 loại phù hợp nhất)
- Narrative phân tích bằng tiếng Việt
- Giao diện Streamlit đơn giản

### Phase 2 — Enhanced Agent (6–8 tuần) [100% HOÀN THÀNH]

**Mục tiêu:** Nâng cao chất lượng phân tích và trải nghiệm người dùng.

| Task | Mô tả | Trạng thái |
|------|-------|------------|
| Chat tương tác Q&A | WebSocket real-time, context-aware conversation | ✅ Đã hoàn thành |
| Multi-sheet analysis | Phân tích quan hệ giữa các sheets | ✅ Đã hoàn thành |
| DOCX export | Xuất báo cáo Word chuyên nghiệp | ✅ Đã hoàn thành |
| Outlier & anomaly detection | Tự động cảnh báo dữ liệu bất thường | ✅ Đã hoàn thành |
| Prompt engineering nâng cao | Cải thiện chất lượng insights | ✅ Đã hoàn thành |
| User session management | Lưu context phân tích trong session | ✅ Đã hoàn thành |
| Cải thiện UI | Thêm preview báo cáo, drag-drop upload, ghim charts, playground | ✅ Đã hoàn thành |

**Deliverables Phase 2 (Đã bàn giao):**
- Chat thông minh về dữ liệu (hỗ trợ đàm thoại dài hạn > 20 lượt Q&A giữ context nhờ Running Memory).
- Báo cáo DOCX + PDF chuyên nghiệp offline siêu tốc.
- Tự động phát hiện và giải thích điểm dữ liệu dị biệt (anomalies).
- Giao diện Streamlit Dashboard hai cột cao cấp với Pinboard Gallery và Code Playground an toàn qua Pandas Sandbox.
- **Rà soát & Hardening:** Gia cố an toàn chống lỗi chia cho 0 (`ZeroDivisionError`) khi người dùng tải lên sheet dữ liệu trống/lỗi cấu trúc; loại bỏ hoàn toàn các cảnh báo Pandas & Pydantic cũ, mang lại suite kiểm thử 29/29 test cases xanh lục 100% không cảnh báo.

---

### Phase 3 — Production Ready (8–10 tuần) [HOÀN THÀNH CÁC TUẦN CỐT LÕI 1, 2 & 3]

**Mục tiêu:** Sẵn sàng cho môi trường production và scale.

| Hạng mục / Tuần | Mô tả | Trạng thái |
|-----------------|-------|------------|
| **Tuần 1: ORM Database** | Thiết lập SQLAlchemy ORM CSDL quan hệ với Dual-Engine Fallback (SQLite Fallback) | ✅ Hoàn thành (100% Green) |
| **Tuần 2: JWT Authentication** | Đăng ký, đăng nhập JWT, OAuth2 Bearer flow (Swagger), băm mật khẩu PBKDF2 an toàn | ✅ Hoàn thành (100% Green) |
| **Tuần 3: Multi-tenant Isolation** | Phân rã dữ liệu file và profile theo người dùng với cô lập thư mục vật lý và CSDL | ✅ Hoàn thành (100% Green) |
| **Các hạng mục còn lại** | Celery queue, React UI frontend, Cache, Admin Dashboard, Performance optimization | ⏳ Kế hoạch tiếp theo |

**Deliverables Phase 3:**
- Hệ thống multi-user, production-ready
- Xử lý file Excel đến 500MB
- Lịch sử phân tích, so sánh theo thời gian
- Dashboard admin
- Tích hợp bảo mật 39/39 test cases GREEN 100% không cảnh báo.

---

## 7. Cấu Trúc Thư Mục Dự Án

```
excelmind-agent/
│
├── 📁 backend/
│   ├── 📁 app/
│   │   ├── main.py                    # FastAPI app entry point
│   │   ├── config.py                  # Settings, env vars
│   │   │
│   │   ├── 📁 api/
│   │   │   ├── routes/
│   │   │   │   ├── upload.py          # POST /upload
│   │   │   │   ├── analyze.py         # POST /analyze
│   │   │   │   ├── chat.py            # WebSocket /chat
│   │   │   │   └── report.py          # GET /report/{id}
│   │   │   └── dependencies.py        # Auth, session middleware
│   │   │
│   │   ├── 📁 agents/
│   │   │   ├── orchestrator.py        # LangGraph workflow graph
│   │   │   ├── data_reader.py         # Agent đọc & parse Excel
│   │   │   ├── data_analyst.py        # Agent phân tích thống kê
│   │   │   ├── chart_generator.py     # Agent sinh biểu đồ
│   │   │   ├── insight_extractor.py   # Agent tổng hợp insights
│   │   │   ├── report_writer.py       # Agent tạo báo cáo
│   │   │   └── chat_agent.py          # Agent chat Q&A
│   │   │
│   │   ├── 📁 tools/                  # LangChain tools cho agents
│   │   │   ├── excel_tools.py
│   │   │   ├── pandas_tools.py
│   │   │   └── chart_tools.py
│   │   │
│   │   ├── 📁 services/
│   │   │   ├── excel_parser.py        # Đọc file Excel
│   │   │   ├── data_profiler.py       # Data profiling & EDA
│   │   │   ├── visualizer.py          # Plotly / Matplotlib wrapper
│   │   │   └── report_exporter.py     # PDF / DOCX export
│   │   │
│   │   ├── 📁 models/
│   │   │   ├── schemas.py             # Pydantic request/response models
│   │   │   └── state.py               # LangGraph state definitions
│   │   │
│   │   └── 📁 prompts/
│   │       ├── analysis_prompts.py    # Prompt templates phân tích
│   │       ├── report_prompts.py      # Prompt templates báo cáo
│   │       └── chat_prompts.py        # Prompt templates chat
│   │
│   ├── 📁 templates/
│   │   ├── report_template.html       # HTML template cho PDF
│   │   └── report_template.docx       # DOCX template
│   │
│   └── 📁 tests/
│       ├── test_parser.py
│       ├── test_agents.py
│       └── test_api.py
│
├── 📁 frontend/
│   ├── app.py                         # Streamlit main app (MVP)
│   ├── 📁 pages/
│   │   ├── upload.py                  # Trang upload file
│   │   ├── analysis.py                # Trang xem kết quả
│   │   └── chat.py                    # Trang chat
│   └── 📁 components/
│       ├── file_uploader.py
│       └── chart_viewer.py
│
├── 📁 data/
│   ├── 📁 uploads/                    # File Excel được upload
│   ├── 📁 reports/                    # Báo cáo đã sinh
│   └── 📁 charts/                     # Biểu đồ export
│
├── 📁 docs/
│   ├── PROJECT.md                     # Tài liệu này
│   ├── API.md                         # API documentation
│   └── ARCHITECTURE.md                # Kiến trúc chi tiết
│
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

## 8. User Stories Chính

### Epic 1: Phân Tích Cơ Bản

| ID | User Story | Priority |
|----|-----------|----------|
| US-01 | Là một BA, tôi muốn upload file Excel và nhận báo cáo phân tích đầy đủ trong < 2 phút, để tiết kiệm thời gian làm thủ công. | **High** |
| US-02 | Là một kế toán, tôi muốn hệ thống tự động phát hiện số liệu bất thường trong bảng lương, để tránh sai sót trước khi submit. | **High** |
| US-03 | Là một manager, tôi muốn nhận executive summary ngắn gọn về KPIs, để hiểu nhanh tình hình mà không cần đọc báo cáo dài. | **High** |
| US-04 | Là một analyst, tôi muốn export báo cáo ra PDF chuyên nghiệp có biểu đồ, để gửi cho stakeholders. | **High** |

### Epic 2: Tương Tác Chat

| ID | User Story | Priority |
|----|-----------|----------|
| US-05 | Là người dùng, tôi muốn hỏi "Sản phẩm nào bán chạy nhất tháng 3?" và nhận câu trả lời kèm biểu đồ, để drill-down nhanh. | **High** |
| US-06 | Là người dùng, tôi muốn hỏi nhiều câu liên tiếp và AI nhớ context, để không phải hỏi lại từ đầu. | **Medium** |
| US-07 | Là người dùng, tôi muốn nhận gợi ý câu hỏi từ AI dựa trên dữ liệu, để biết nên khám phá gì thêm. | **Medium** |

### Epic 3: Báo Cáo Nâng Cao

| ID | User Story | Priority |
|----|-----------|----------|
| US-08 | Là một analyst, tôi muốn so sánh doanh thu Q1 vs Q2 từ 2 sheet khác nhau, để thấy được growth. | **Medium** |
| US-09 | Là người dùng, tôi muốn download báo cáo dạng DOCX để chỉnh sửa thêm trước khi gửi. | **Medium** |
| US-10 | Là admin, tôi muốn xem lịch sử các lần phân tích, để so sánh kết quả theo thời gian. | **Low** |

---

## 9. Rủi Ro & Giải Pháp

| # | Rủi ro | Mức độ | Giải pháp |
|---|--------|--------|-----------|
| R01 | File Excel có format không chuẩn (merged cells, multi-header) | **Cao** | Xây dựng pre-processing pipeline mạnh, fallback parsing strategies |
| R02 | LLM sinh insights sai hoặc không chính xác | **Cao** | Thêm validation layer, human-readable warnings, "confidence score" |
| R03 | Chi phí API LLM tăng cao khi scale | **Trung bình** | Ưu tiên Groq (rẻ), cache kết quả LLM, giới hạn token per request |
| R04 | File Excel quá lớn (>100MB) gây timeout | **Trung bình** | Dùng polars cho file lớn, async processing, chunking data |
| R05 | Biểu đồ không phù hợp với loại dữ liệu | **Trung bình** | Rule-based chart selection + LLM verification trước khi render |
| R06 | Báo cáo PDF lỗi font tiếng Việt | **Thấp** | Test kỹ WeasyPrint với font Vietnamese, bundle font vào Docker |
| R07 | Context chat bị mất khi session timeout | **Thấp** | Lưu session state vào Redis với TTL hợp lý |
| R08 | Người dùng upload file nhạy cảm / bảo mật | **Trung bình** | Tự động xóa file sau processing, option encrypt at rest |

---

## 10. Roadmap Tương Lai

```
2025 Q1-Q2          2025 Q3              2025 Q4             2026+
    │                   │                    │                  │
    ▼                   ▼                    ▼                  ▼
┌─────────┐       ┌──────────┐        ┌──────────┐      ┌──────────────┐
│  Phase 1│       │ Phase 2  │        │ Phase 3  │      │   Future     │
│   MVP   │──────▶│ Enhanced │───────▶│Production│─────▶│   Vision     │
│         │       │  Agent   │        │  Ready   │      │              │
│ • Upload│       │ • Chat   │        │ • React  │      │ • Plugin     │
│ • Parse │       │ • Multi- │        │   UI     │      │   ecosystem  │
│ • Analyze       │   sheet  │        │ • Auth   │      │ • API public │
│ • PDF   │       │ • DOCX   │        │ • Scale  │      │ • Mobile app │
│ • Basic │       │ • Anomaly│        │ • History│      │ • BI integr. │
│   UI    │       │   detect │        │ • Forecast       │ • AutoML     │
└─────────┘       └──────────┘        └──────────┘      └──────────────┘
```

### Tầm Nhìn Dài Hạn

- **Plugin Ecosystem:** Cho phép developer tạo custom analysis plugins.
- **Public API:** Cung cấp API để tích hợp vào các hệ thống khác (ERP, CRM).
- **Mobile App:** React Native app cho phép chụp ảnh bảng số liệu và phân tích.
- **BI Integration:** Kết nối với Tableau, Power BI, Google Looker Studio.
- **AutoML Layer:** Tự động training model dự báo từ dữ liệu lịch sử.
- **SaaS Model:** Triển khai dưới dạng SaaS với subscription tiering.

---

## Phụ Lục

### A. Yêu Cầu Hệ Thống

| Thành phần | Yêu cầu tối thiểu |
|------------|-------------------|
| Python | 3.11+ |
| RAM | 4GB (8GB khuyến nghị) |
| CPU | 2 cores (4 cores khuyến nghị) |
| Storage | 10GB free |
| Docker | 24.0+ |

### B. Biến Môi Trường Chính

```bash
# LLM APIs
GROQ_API_KEY=...
ANTHROPIC_API_KEY=...
OPENAI_API_KEY=...

# App Config
LLM_PRIMARY=groq                     # groq | claude | openai
MAX_FILE_SIZE_MB=100
MAX_TOKENS_PER_REQUEST=4000
SESSION_TTL_MINUTES=60

# Storage
UPLOAD_DIR=./data/uploads
REPORT_DIR=./data/reports
REDIS_URL=redis://localhost:6379
```

### C. Định Nghĩa "Báo Cáo Hoàn Chỉnh"

Một báo cáo được coi là hoàn chỉnh khi bao gồm đủ:

1. **Executive Summary** — Tóm tắt 5–7 dòng cho lãnh đạo
2. **Data Overview** — Tổng quan cấu trúc dữ liệu (số rows, columns, sheets)
3. **Key Metrics** — Bảng KPIs và chỉ số quan trọng
4. **Visual Analysis** — Tối thiểu 3 biểu đồ phù hợp ngữ cảnh
5. **Insights & Findings** — 5–10 phát hiện quan trọng
6. **Anomalies & Warnings** — Dữ liệu bất thường cần chú ý
7. **Recommendations** — 3–5 khuyến nghị có thể hành động ngay

---

*Tài liệu này được duy trì bởi team ExcelMind Agent. Cập nhật lần cuối: 2025.*
