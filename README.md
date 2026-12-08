# Ứng dụng Học máy trong Phân loại Văn bản nguyên bản, Văn bản AI và Văn bản lai

> **Official Implementation** — Kho lưu trữ mã nguồn và cài đặt thực nghiệm cho báo cáo nghiên cứu bài toán phát hiện và phân loại văn bản đa lớp (3-class text classification): **Văn bản nguyên bản (Human)**, **Văn bản AI tạo sinh (AI-generated)** và **Văn bản lai (Hybrid)**.

---

## 📌 Tóm tắt (Abstract)

Sự bùng nổ của các mô hình ngôn ngữ lớn (LLMs) đặt ra thách thức lớn trong việc xác thực nguồn gốc văn bản, đặc biệt là các văn bản lai được đồng sáng tạo giữa con người và AI. Nghiên cứu này xây dựng và đánh giá một quy trình học máy cổ điển hoàn chỉnh sử dụng biểu diễn đặc trưng **TF-IDF** kết hợp với hai mô hình phân loại tuyến tính và xác suất là **Multinomial Naive Bayes** và **Multinomial Logistic Regression** (tối ưu hóa hàm mất mát Cross-Entropy với điều chuẩn L2). Thực nghiệm trên bộ dữ liệu **DAIGT V2** mở rộng cho thấy Multinomial Logistic Regression đạt hiệu năng vượt trội với **91.11% Accuracy**, **90.95% Macro-F1** và **98.50% AUC-ROC**.

---

## ⚙️ Quy trình thực nghiệm (Methodology Pipeline)

```text
Raw Text (DAIGT V2 + Hybrid)
      │
      ▼
[1. Preprocessing] ──► Làm sạch, chuẩn hóa văn bản
      │
      ▼
[2. Feature Extraction] ──► Vector hóa TF-IDF
      │
      ▼
[3. Model Training] ──► Multinomial Naive Bayes | Multinomial Logistic Regression (L2)
      │
      ▼
[4. Evaluation] ──► Accuracy, Macro-F1, AUC-ROC, Confusion Matrix
