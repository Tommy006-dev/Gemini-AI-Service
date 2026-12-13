# Gemini-AI-Service

Hệ thống gồm 2 service chạy song song, giao diện là file HTML mở trực tiếp bằng trình duyệt:

| Thành phần | Cổng | Lệnh chạy |
|---|---|---|
| AI Service (gọi Gemini) | 8001 | `uvicorn ai_service:app --port 8001` |
| Blog Service (lưu SQLite `blog.db`) | 8000 | `uvicorn blog_service:app --port 8000` |
| Giao diện | - | mở file `frontend.html` |

## Yêu cầu

- Python 3.10 trở lên, đã tick **Add Python to PATH** khi cài (kiểm tra: `python --version`)
- Kết nối mạng (để cài thư viện và gọi Gemini)
- Một Gemini API Key, tạo tại Google AI Studio: https://aistudio.google.com/apikey

## Bước 1: Lấy key và dán vào file `.env`

Trong thư mục `src`, mở file `.env` và ghi một dòng (không có dấu cách, không có dấu ngoặc kép):

```
GEMINI_API_KEY=key_cua_ban
```

## Cách 1: Chạy tự động

Bấm đúp file `start_all.bat`. File này tự tạo môi trường ảo, cài thư viện, khởi tạo database, mở 2 service và mở giao diện.

## Cách 2: Chạy thủ công (từng bước)

Dùng khi `start_all.bat` bị lỗi, hoặc khi bạn dùng macOS/Linux. **Tất cả lệnh phải chạy trong thư mục `src`** (nơi có `ai_service.py`, `blog_service.py`, `dp.py`), vì file `blog.db` và `.env` được đọc theo thư mục hiện tại.

### 1. Mở terminal tại thư mục `src`

Windows: mở thư mục `src` trong File Explorer, bấm vào thanh địa chỉ, gõ `cmd` rồi Enter. Hoặc dùng lệnh:

```
cd đường\dẫn\tới\src
```

### 2. Tạo môi trường ảo (chỉ làm lần đầu)

Windows:

```
python -m venv .venv
```

macOS/Linux:

```
python3 -m venv .venv
```

### 3. Cài thư viện (chỉ làm lần đầu)

Windows:

```
.venv\Scripts\python.exe -m pip install google-genai fastapi uvicorn httpx python-multipart python-dotenv tzdata
```

macOS/Linux:

```
.venv/bin/python -m pip install google-genai fastapi uvicorn httpx python-multipart python-dotenv tzdata
```

> Các lệnh trên gọi thẳng Python trong `.venv` nên **không cần "activate"**. Nếu muốn activate: Windows CMD dùng `.venv\Scripts\activate`, PowerShell dùng `.venv\Scripts\Activate.ps1` (nếu báo lỗi execution policy thì chạy `Set-ExecutionPolicy -Scope Process Bypass` trước), macOS/Linux dùng `source .venv/bin/activate`. Sau khi activate có thể gõ ngắn `python`, `pip` thay cho đường dẫn đầy đủ.

### 4. Khởi tạo database (an toàn khi chạy lại)

Windows:

```
.venv\Scripts\python.exe dp.py
```

macOS/Linux:

```
.venv/bin/python dp.py
```

Kết quả mong đợi: `Đã khởi tạo Database 'blog.db' và bảng 'blog_posts' thành công!`

### 5. Chạy AI Service (terminal thứ nhất)

Windows:

```
.venv\Scripts\python.exe -m uvicorn ai_service:app --port 8001
```

macOS/Linux:

```
.venv/bin/python -m uvicorn ai_service:app --port 8001
```

Thành công khi thấy dòng `Uvicorn running on http://127.0.0.1:8001`. **Giữ nguyên cửa sổ này, không đóng.**

### 6. Chạy Blog Service (terminal thứ hai)

Mở thêm một terminal mới, cũng tại thư mục `src`, rồi chạy:

Windows:

```
.venv\Scripts\python.exe -m uvicorn blog_service:app --port 8000
```

macOS/Linux:

```
.venv/bin/python -m uvicorn blog_service:app --port 8000
```

Thành công khi thấy `Uvicorn running on http://127.0.0.1:8000`. Giữ nguyên cửa sổ này.

### 7. Mở giao diện

Bấm đúp file `frontend.html` (hoặc kéo thả vào trình duyệt). Giao diện gọi API tại `http://localhost:8000/api`.

Có thể kiểm tra nhanh 2 service bằng trang tài liệu tự sinh của FastAPI:

- http://localhost:8001/docs (AI Service)
- http://localhost:8000/docs (Blog Service)

### 8. Dừng hệ thống

Ở mỗi cửa sổ terminal đang chạy service, nhấn `Ctrl + C` rồi đóng cửa sổ.

## Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
|---|---|
| `'python' is not recognized` | Chưa cài Python hoặc chưa thêm vào PATH. Cài lại Python và tick **Add Python to PATH**. Trên macOS/Linux dùng `python3`. |
| `ModuleNotFoundError: No module named ...` | Chưa cài thư viện, hoặc đang chạy bằng Python ngoài `.venv`. Làm lại bước 3 và luôn dùng `.venv\Scripts\python.exe`. |
| Lỗi liên quan `api_key` / `GEMINI_API_KEY` | File `.env` thiếu hoặc sai key. Kiểm tra `.env` nằm trong thư mục `src`, đúng dạng `GEMINI_API_KEY=...` và không thừa dấu cách. |
| `Address already in use` / `[Errno 10048]` | Cổng 8000 hoặc 8001 đang bị chương trình khác dùng (thường do lần chạy trước chưa tắt). Đóng cửa sổ service cũ, hoặc tìm tiến trình: `netstat -ano \| findstr :8001` rồi `taskkill /PID <số PID> /F`. |
| Giao diện báo lỗi kết nối / không tải được bài viết | Chưa bật đủ 2 service, hoặc bật sai thứ tự. Bật AI Service (8001) trước, Blog Service (8000) sau, rồi tải lại trang. |
| Tạo bài viết báo lỗi từ AI Service (quota, 429...) | Hết hạn mức miễn phí của Gemini API. Đợi một lúc rồi thử lại, hoặc dùng key khác. |
| Mất dữ liệu bài viết | `blog.db` được tạo trong thư mục đang đứng khi chạy. Luôn chạy các lệnh trong thư mục `src` để dùng cùng một file `blog.db`. |
