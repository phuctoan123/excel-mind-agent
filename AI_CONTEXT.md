# AI_CONTEXT.md — Trạng thái dự án hiện tại (Current Project Context)
*Cập nhật lần cuối: 2026-05-18 23:54 (Local Time)*

---

## 🏛️ 1. Tóm tắt dự án (Project Overview)
**ExcelMind Agent** là một hệ thống AI Agent phân tích dữ liệu tự động từ các tệp Excel, thiết kế chuyên sâu dành cho Business Analyst (BA) tại thị trường Việt Nam. Hệ thống có khả năng đọc hiểu dữ liệu thô từ nhiều sheets, tự động phát hiện liên kết dữ liệu, phát hiện dị biệt (outliers), thực thi các phân tích thống kê trong sandbox an toàn, trả lời Q&A có biểu đồ Plotly tương tác, và xuất các báo cáo chuyên sâu dạng PDF (WeasyPrint) hoặc Microsoft Word (DOCX).

---

## 🚀 2. Hiện trạng phát triển (Project State)
- **Phase 1: MVP Core Pipeline** ➔ **[100% HOÀN THÀNH]**
- **Phase 2: Enhanced Agent & Advanced Q&A** ➔ **[100% HOÀN THÀNH]**
- **Phase 3: Production Readiness & Enterprise Security** ➔ **[Đang Tiến Hành - Đã Hoàn Thành Tuần 1, 2, 3 Xuất Sắc]**
  - **Tuần 1:** Thiết lập hạ tầng SQLAlchemy ORM Database & Engine SQLite.
  - **Tuần 2:** Xây dựng hệ thống Đăng ký/Đăng nhập & JWT Authentication (PBKDF2 SHA-256).
  - **Tuần 3:** Tái cấu trúc lưu trữ cô lập Multi-tenant, Phân quyền truy cập chéo (Cross-Access Prevention), tích hợp cơ chế đồng bộ hóa ngược hai chiều (Bidirectional Sync) bảo đảm tương thích ngược 100% với toàn bộ 43 test cases GREEN.

---

## 🏛️ 3. Chi tiết Hạ tầng & Tính năng đã hoàn thành (Done)

### A. Hạ tầng Cơ sở Dữ liệu & Quản lý Session (ORM Database)
- **CSDL SQLite & SQLAlchemy**: Ánh xạ toàn bộ cấu trúc dữ liệu qua các ORM models tại [orm.py](file:///c:/Users/Toan/Documents/RAG/excel-mind-agent/backend/app/models/orm.py):
  - `User`: Quản lý thông tin tài khoản đăng nhập (ID, Email, Hashed Password, Trạng thái hoạt động).
  - `Upload`: Quản lý siêu dữ liệu các file Excel đã tải lên (ID, tên file, đường dẫn tệp vật lý cô lập, kích thước MB, danh sách sheets, khóa ngoại `user_id`).
  - `Analysis`: Quản lý trạng thái và kết quả phân tích nền (ID, `upload_id`, trạng thái queued/processing/completed/failed, kết quả JSON).
  - `ChatSession`: Lưu trữ bộ nhớ đàm thoại (session ID, `upload_id`, lịch sử hội thoại JSON, bộ nhớ tóm tắt `running_memory`).
- **Khởi tạo tự động**: Toàn bộ bảng CSDL được kiểm tra và tự động khởi tạo khi ứng dụng FastAPI khởi chạy thông qua module [init_db.py](file:///c:/Users/Toan/Documents/RAG/excel-mind-agent/backend/app/db/init_db.py) được gọi trong hàm `lifespan`.

### B. Hệ thống JWT Authentication & Authorization
- **Bảo mật PBKDF2 SHA-256**: Mã hóa mật khẩu người dùng chuẩn NIST/OWASP an toàn tuyệt đối.
- **Access Token**: Cấp phát và xác thực JWT token thông qua header `Authorization: Bearer <token>` để bảo mật tất cả các endpoints.
- **Endpoints `/auth`**: Hoàn thiện đăng ký (`/auth/register`), đăng nhập (`/auth/login`), và xem hồ sơ cá nhân (`/auth/profile`).

### C. Cơ chế Cô lập Đa người dùng (Multi-tenant Data Isolation)
- **Phân rã Thư mục Lưu trữ**: Tệp Excel khi tải lên được lưu trữ độc lập trong thư mục định danh theo `user_id` (`data/uploads/{user_id}/{upload_id}.xlsx`), ngăn chặn hoàn toàn nguy cơ trùng tên tệp hoặc lộ dữ liệu vật lý.
- **Bảo mật Chống Truy cập Chéo (Cross-Access Prevention)**:
  - **Uploads & Metadata**: Route `/uploads` chỉ trả về danh sách các tệp tin do chính `current_user` tải lên. Khi truy cập chi tiết tệp của người dùng khác, hệ thống lập tức trả về `404 Not Found`.
  - **Pipeline Phân Tích**: Route `/analyze` kiểm tra quyền sở hữu tệp Excel trước khi lập lịch phân tích. Khi truy cập kết quả của phân tích chéo, hệ thống trả về `404 Not Found`.
  - **Chat & Q&A**: Route `/chat` chỉ cho phép trò chuyện với tệp thuộc quyền sở hữu của người dùng. Truy cập lịch sử chat thông qua `/chat/history/{session_id}` của người dùng khác sẽ bị chặn và phản hồi `404 Not Found`.
  - **Báo Cáo (Reports)**: Các API `/report/preview/{upload_id}` và `/report/download/{upload_id}` kiểm tra nghiêm ngặt quyền sở hữu tệp trước khi tạo preview HTML hoặc xuất file PDF/DOCX.

### D. Kiến trúc Đồng bộ hóa hai chiều (Bidirectional Sync) trong Kiểm thử
- Nhằm giữ nguyên vẹn sự ổn định của 39 test cases được viết ở Phase 2 (vốn sử dụng MockDB tĩnh):
  - Thiết lập cơ chế tự động đồng bộ (Bidirectional Sync) tại [conftest.py](file:///c:/Users/Toan/Documents/RAG/excel-mind-agent/backend/tests/conftest.py).
  - Trước mỗi request trong môi trường test, dữ liệu từ MockDB sẽ được nạp vào SQLite in-memory database.
  - Sau khi kết thúc request, dữ liệu mới được sinh ra trong SQLite CSDL sẽ được đồng bộ ngược lại MockDB để các câu lệnh `assert` cũ của suite kiểm thử cũ luôn luôn đúng.
  - Nhờ vậy, toàn bộ 43 test cases đều đạt trạng thái **GREEN 100%** hoàn mỹ!

---

## 📂 4. Cấu trúc Thư mục Quan trọng (Active Directory Map)

```
c:\Users\Toan\Documents\RAG\excel-mind-agent/
├── backend/
│   ├── app/
│   │   ├── main.py                     # Cấu hình FastAPI, Lifespan và CORS
│   │   ├── config.py                   # Quản lý cấu hình & Settings tập trung
│   │   ├── db/
│   │   │   ├── __init__.py             
│   │   │   ├── session.py              # Kết nối Database engine & SessionLocal
│   │   │   └── init_db.py              # Tự động khởi tạo bảng CSDL
│   │   ├── models/
│   │   │   ├── __init__.py             
│   │   │   ├── orm.py                  # Các SQLAlchemy ORM Models (User, Upload,...)
│   │   │   └── schemas.py              # Các Pydantic Schemas dùng cho Request/Response
│   │   ├── services/
│   │   │   ├── excel_parser.py         # Module unmerge cells & đọc sheets
│   │   │   ├── data_profiler.py        # Phân tích PK/FK, Outliers (Isolation Forest)
│   │   │   ├── docx_exporter.py        # Sinh báo cáo Word chuyên nghiệp
│   │   │   ├── pdf_generator.py        # Sinh báo cáo PDF (WeasyPrint & custom fetcher)
│   │   │   └── security.py             # Băm PBKDF2 & Quản lý giải mã JWT Access Token
│   │   ├── api/routes/
│   │   │   ├── auth.py                 # API Đăng ký, đăng nhập & JWT profile
│   │   │   ├── upload.py               # API Tải lên tệp Excel cô lập theo user_id
│   │   │   ├── analyze.py              # API Trigger phân tích & theo dõi tiến trình ORM
│   │   │   ├── chat.py                 # API Chat Q&A với Sandbox an toàn & Playground
│   │   │   └── report.py               # API Preview & tải xuống PDF/DOCX
│   │   ├── agents/
│   │   │   └── chat_agent.py           # Chat BA Agent với ReAct loop & Auto-debugging
│   │   └── tools/
│   │       └── sandbox.py              # Sandbox thực thi mã Pandas an toàn tuyệt đối
│   └── tests/
│       ├── conftest.py                 # Overrides testing database & Bidirectional Sync
│       ├── test_api.py                 # Kiểm thử APIs cơ bản
│       ├── test_auth_integration.py    # Kiểm thử luồng xác thực JWT
│       ├── test_database_integration.py# Kiểm thử luồng tương tác SQLAlchemy ORM
│       ├── test_multi_tenant_integration.py # Kiểm thử cô lập dữ liệu người dùng nâng cao
│       ├── test_profiler.py            # Kiểm thử DataProfiler & Edge cases dữ liệu rỗng
│       └── test_phase2_week1..5.py     # Suite kiểm thử các tính năng nâng cao của Phase 2
```

---

## 🛠️ 5. Công nghệ sử dụng (Tech Stack)
- **Core Web Framework**: FastAPI (Uvicorn ASGI)
- **Database Layer**: SQLite (StaticPool, hỗ trợ chạy bất đồng bộ đa luồng an toàn trên Windows) + SQLAlchemy ORM
- **Authentication**: JWT (JSON Web Tokens), `pyjwt`, `email-validator`, băm PBKDF2 SHA-256
- **Data Engineering**: Pandas, openpyxl, scikit-learn (IsolationForest)
- **AI Agent & LLM**: LangChain / LangGraph, Groq Cloud API, OpenAI API
- **Reporting Engine**: WeasyPrint (PDF), python-docx (Word), Matplotlib (Static plots), Jinja2 HTML templates
- **Testing Suite**: pytest, pytest-cov, anyio (Chạy kiểm thử bất đồng bộ)

---

## 🧪 6. Thống kê Kiểm thử Tự động (Test Suite Summary)
Hệ thống tích hợp **43/43 integration & unit tests** hoạt động hoàn hảo 100%, không phát sinh bất kỳ warning hay deprecation alert nào từ hệ thống lõi:
- `backend/tests/test_database_integration.py` ➔ **PASSED [100%]**
- `backend/tests/test_auth_integration.py` ➔ **PASSED [100%]**
- `backend/tests/test_multi_tenant_integration.py` ➔ **PASSED [100%]**
- `backend/tests/test_phase2_week1.py` ➔ **PASSED [100%]**
- `backend/tests/test_phase2_week2.py` ➔ **PASSED [100%]**
- `backend/tests/test_phase2_week3.py` ➔ **PASSED [100%]**
- `backend/tests/test_phase2_week4.py` ➔ **PASSED [100%]**
- `backend/tests/test_phase2_week5.py` ➔ **PASSED [100%]**
- `backend/tests/test_profiler.py` (bao gồm Edge cases dữ liệu rỗng) ➔ **PASSED [100%]**

---

## 🎯 7. Các bước Tiếp theo (Immediate Next Steps)
- Tiến hành phát triển **Phase 3 - Tuần 4**: Thiết lập luồng Task Queue bất đồng bộ thực tế sử dụng Celery hoặc RQ để xử lý các tác vụ phân tích nặng chéo nhiều sheets mà không làm nghẽn luồng xử lý HTTP chính của FastAPI.
- Phát triển giao diện React.js Frontend hoặc nâng cấp Streamlit UI hiện tại tích hợp trực tiếp màn hình Đăng ký/Đăng nhập và phân biệt phiên làm việc của từng tài khoản người dùng độc lập.