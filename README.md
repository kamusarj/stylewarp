# 🎨 GAN-Based Image Style Transfer

Ứng dụng chuyển đổi phong cách hình ảnh sử dụng kiến trúc mạng GAN (CycleGAN).

---

## 🚀 Giới thiệu

Dự án này triển khai bài toán **Image Style Transfer** bằng mô hình **CycleGAN**, cho phép chuyển đổi ảnh từ một phong cách này sang phong cách khác mà **không cần dữ liệu ghép cặp**.

Ví dụ:
- Ảnh phong cảnh → tranh Van Gogh
- Tranh Van Gogh → ảnh phong cảnh

---

## 🧠 Kiến trúc mô hình

CycleGAN bao gồm:
- 2 Generator:
  - G: X → Y
  - F: Y → X
- 2 Discriminator:
  - DX: phân biệt ảnh trong domain X
  - DY: phân biệt ảnh trong domain Y

### Loss function:
- Adversarial Loss
- Cycle Consistency Loss
- Identity Loss (tuỳ chọn)

---

## 📂 Cấu trúc project

```
.
├── app.py
├── models/
│   ├── gen_g.keras
│   └── gen_f.keras
├── CycleGAN_vangogh.ipynb
└── README.md
```

⚠️ **Lưu ý:**  
Các file model không được push lên GitHub do kích thước lớn (>100MB).

👉 Tải model tại đây:  
- Generator G: https://drive.google.com/file/d/1tVNKdLexRYZOU9_D8k2vVA5mJsmW2XL7/view?usp=sharing
- Generator F: https://drive.google.com/file/d/1tLVDMwkAGYigjB3AuVbsx6f1pwjbfQUJ/view?usp=sharing

Sau khi tải về, tạo thư mục `models/` rồi đặt vào như cấu trúc trên.

---

## ⚙️ Cài đặt

### 1. Clone repo
```bash
git clone https://github.com/kamusarj/stylewarp.git
cd stylewarp
```

### 2. 🐍 Tạo môi trường ảo với Python 3.10 (nếu chưa tạo)

> ⚠️ Đảm bảo bạn đã cài Python 3.10 trước đó.

```bash
py -3.10 -m venv venv
```

Kích hoạt môi trường ảo:

- **Windows (PowerShell):**

```powershell
.\venv\Scripts\activate.ps1
```

- **Windows (CMD):**

```cmd
.\venv\Scripts\activate.bat
```
hoặc
```cmd
.\venv\Scripts\activate
```

- **macOS/Linux:**

```bash
source venv/bin/activate
```

---

### 3. 📦 Cài đặt các thư viện phụ thuộc

```bash
pip install -r requirements.txt
```

---

### 4. ▶️ Chạy ứng dụng

```bash
streamlit run app.py
```

Mở trình duyệt tại:
```
http://localhost:8501
```

---

## 🖼️ Cách sử dụng

1. Chọn kiểu chuyển đổi
2. Upload ảnh (jpg/png)
3. Nhấn **Submit**
4. Xem kết quả và tải xuống ảnh

---

## 🔧 Xử lý ảnh

### Preprocessing:
- Resize về (256, 256)
- Chuẩn hóa pixel về [-1, 1]

### Postprocessing:
- Scale lại về [0, 255]
- Convert sang ảnh hiển thị

---

## 📊 Dataset

- Ảnh phong cảnh tự nhiên
- Ảnh tranh Van Gogh

(Có thể sử dụng dataset từ Kaggle hoặc CycleGAN dataset)

---

## 📌 Công nghệ sử dụng

- Python
- TensorFlow / Keras
- Streamlit
- NumPy
- PIL

---

## 💡 Hướng phát triển

- Thêm nhiều phong cách khác (Monet, Ukiyo-e,...)
- Deploy lên web (HuggingFace, Render)
- Tối ưu tốc độ xử lý
- Hỗ trợ real-time

---

## 👤 Tác giả

- Bùi Hoàng Linh

---

## 📜 License

Dự án phục vụ mục đích học tập và nghiên cứu.

