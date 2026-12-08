

### 📝 File README.md hoàn chỉnh (đã có ảnh minh họa)

Dưới đây là file README đã được cập nhật, tôi đã thêm phần **"Demo"** ở trên cùng để bạn chèn ảnh `anh_12.png` vào. Bạn chỉ cần copy toàn bộ nội dung này, dán vào file `README.md` của bạn là xong.

```markdown
# 📚 EduSmart - Hệ thống Quản lý Học tập Thông minh

![Demo Chatbot](anh12.png)
*Hình ảnh: Chatbot AI hỗ trợ tóm tắt và gợi ý tài liệu cho sinh viên.*

EduSmart là một nền tảng học tập tích hợp AI, hỗ trợ sinh viên và giảng viên trong việc quản lý tài liệu, tương tác nhóm, làm bài tập trắc nghiệm và đặc biệt là **trò chuyện với tài liệu (RAG - Retrieval-Augmented Generation)**.

## 🌟 Tính năng chính

- **Quản lý tài liệu thông minh:** Upload, xem, tải và quản lý tài liệu PDF trên AWS S3.
- **Trợ lý AI (RAG):** Hỏi đáp, tóm tắt tài liệu dựa trên nội dung thực tế của file PDF.
- **Xử lý PDF Scan (OCR):** Tự động phát hiện file ảnh scan, bỏ qua trang trắng và trích xuất văn bản bằng Tesseract OCR.
- **Lớp học & Nhóm học tập:** Tạo lớp, thêm sinh viên, tạo nhóm thảo luận với mã mời.
- **Hệ thống Quiz & Bài tập:** Giáo viên tạo đề trắc nghiệm tự động từ tài liệu, sinh viên làm bài và nhận điểm.
- **Diễn đàn & Thông báo:** Chat real-time, thả cảm xúc, nhận thông báo về bài tập và tài liệu mới.
- **Xác thực bảo mật:** Đăng ký/Đăng nhập với xác thực OTP qua Email và mã hóa mật khẩu BCrypt.

---

## 🛠️ Yêu cầu hệ thống

- **Python:** 3.9 trở lên
- **Hệ điều hành:** Windows / macOS / Linux
- **Tài khoản AWS:** Có S3 Bucket để lưu trữ file.
- **OpenAI API Key:** Để sử dụng Embeddings và LLM.

### Phần mềm phụ trợ bắt buộc (cho tính năng OCR)
Nếu bạn muốn xử lý các file PDF dạng ảnh scan, cần cài đặt thêm:
1.  **Tesseract OCR:** [Tải tại đây](https://github.com/UB-Mannheim/tesseract/wiki) (Nhớ thêm vào PATH).
2.  **Poppler for Windows:** [Tải tại đây](https://github.com/oschwartz10612/poppler-windows/releases/) (Giải nén và thêm thư mục `bin` vào PATH).

---

## 🚀 Hướng dẫn cài đặt

### 1. Clone dự án và tạo môi trường ảo
```bash
git clone <link-github-cua-ban>
cd web-tai-lieu-sinh-vien
python -m venv venv
# Kích hoạt môi trường ảo:
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate
```

### 2. Cài đặt thư viện
```bash
pip install -r requirements.txt
```
*(Nếu chưa có file requirements.txt, bạn có thể cài trực tiếp các thư viện chính: `fastapi`, `uvicorn`, `langchain`, `langchain-openai`, `langchain-community`, `faiss-cpu`, `boto3`, `pydantic`, `python-multipart`, `pytesseract`, `pdf2image`, `pillow`, `numpy`, `bcrypt`, `python-dotenv`)*

### 3. Cấu hình biến môi trường (`.env`)
Tạo file `.env` ở thư mục gốc với nội dung sau:

```env
# OpenAI
OPENAI_API_KEY=sk-...

# AWS S3
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=ap-southeast-1
AWS_BUCKET_NAME=ten-bucket-cua-ban

# SMTP (Gửi email OTP)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=email-cua-ban@gmail.com
SMTP_PASSWORD=mat-khau-ung-dung-google
```

### 4. Cấu hình đường dẫn OCR trong code
Mở file `main.py`, tìm đến hàm `load_and_index_pdfs_from_s3` và sửa lại đường dẫn Poppler cho đúng với máy bạn:
```python
images = convert_from_path(
    tmp_path, 
    first_page=1, 
    last_page=20, 
    poppler_path=r"C:\poppler\Library\bin" # Sửa đường dẫn này
)
```
*(Nếu Tesseract không tự nhận diện, thêm dòng sau vào đầu file: `pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'`)*

### 5. Khởi chạy Server
```bash
python main.py
```
Server sẽ chạy tại địa chỉ: `http://127.0.0.1:8000`

---

## 📂 Cấu trúc thư mục chính

```
├── assets/                  # Chứa hình ảnh minh họa cho README
├── core/
│   └── database.py          # Quản lý kết nối SQLite, khởi tạo bảng
├── static/                  # Chứa file CSS, JS, ảnh avatar
├── templates/               # Chứa các file HTML (Jinja2)
├── main.py                  # File chạy chính của FastAPI
├── .env                     # Biến môi trường (Không push lên Git)
└── requirements.txt         # Danh sách thư viện
```

---

## 🔄 Luồng xử lý PDF (Quan trọng)

EduSmart sử dụng cơ chế **"Đọc thông minh"** cho file PDF:

1.  **Đọc PDF thông thường:** Hệ thống dùng `PyPDFLoader` để đọc text. Nếu file có chữ (PDF số), nó sẽ đọc ngay lập tức.
2.  **Phát hiện PDF Scan:** Nếu `PyPDFLoader` trả về rỗng (file là ảnh chụp), hệ thống tự động chuyển sang chế độ OCR.
3.  **Lọc trang trắng:** Trước khi OCR, hệ thống dùng thư viện `numpy` để đếm pixel đen. Trang nào quá ít chữ (trang trắng) sẽ bị bỏ qua để tiết kiệm thời gian.
4.  **OCR:** Các trang có nội dung được chuyển thành ảnh, dùng `Tesseract` để đọc chữ (hỗ trợ tiếng Việt và tiếng Anh).
5.  **Tạo Vector Store:** Toàn bộ văn bản sau khi trích xuất được chia nhỏ (chunking) và nhúng (embedding) vào FAISS để phục vụ tính năng Hỏi đáp AI.

> **Lưu ý:** Với file PDF scan có dung lượng lớn (hàng trăm trang), quá trình OCR sẽ mất rất nhiều thời gian. Bạn nên giới hạn số trang (`last_page`) khi test.

---

## 🛡️ Bảo mật
- Mật khẩu được mã hóa bằng **BCrypt**.
- Hỗ trợ nâng cấp mật khẩu cũ (SHA-256) lên BCrypt tự động khi đăng nhập.
- Xác thực tài khoản qua **OTP gửi về Email**.
- Phân quyền rõ ràng: Admin, Teacher, Student.

---

## ❓ Câu hỏi thường gặp (Troubleshooting)

**1. Lỗi `503 Service Unavailable` khi hỏi đáp AI?**
- Nguyên nhân: Chưa có tài liệu nào được index thành công (Vector Store bị rỗng).
- Khắc phục: Kiểm tra log khởi động. Nếu file PDF là ảnh scan, hãy đảm bảo đã cài Tesseract và Poppler.

**2. Lỗi `Unable to get page count. Is poppler installed and in PATH?`**
- Nguyên nhân: Chưa cài đặt Poppler hoặc chưa thêm vào biến môi trường.
- Khắc phục: Cài Poppler và thêm đường dẫn `bin` vào PATH, hoặc chỉ định trực tiếp qua biến `poppler_path` trong code.

**3. Lỗi `TesseractNotFoundError`**
- Nguyên nhân: Chưa cài Tesseract hoặc chưa chỉ định đường dẫn.
- Khắc phục: Thêm dòng `pytesseract.pytesseract.tesseract_cmd = r'...\tesseract.exe'` vào đầu file `main.py`.
