# BÁO CÁO THỰC HÀNH LAB 16

* **Sinh viên thực hiện:** Nguyễn Thị Hương Giang
* **Ngày thực hiện:** 23/04/2026

---

## 1. Mục tiêu bài Lab
Thiết lập một hạ tầng Cloud AI hoàn chỉnh trên nền tảng **Amazon Web Services (AWS)** sử dụng phương thức **Infrastructure as Code (Terraform)**. Triển khai mô hình Machine Learning thực tế trong môi trường mạng an toàn (Private VPC).

## 2. Kiến trúc hệ thống
Hệ thống được triển khai tự động hóa qua Terraform với cấu hình:
* **VPC:** Mạng ảo độc lập với 2 Subnet (Public và Private).
* **Bastion Host (t3.micro):** Trạm trung chuyển đặt tại Public Subnet để truy cập SSH an toàn vào hệ thống nội bộ.
* **ML Node (t3.micro):** Máy chủ huấn luyện mô hình đặt tại Private Subnet, không có IP Public, giao tiếp internet qua NAT Gateway.
* **An ninh:** Sử dụng Security Groups để chặn toàn bộ traffic không cần thiết, chỉ mở cổng 22 (SSH).

## 3. Phương án thực hiện
Do hạn mức tài khoản AWS mới giới hạn số lượng vCPU cho GPU (G/VT instances) ở mức 0, em đã chuyển đổi sang **Phương án dự phòng (Phần 7)**:
* **Thuật toán:** LightGBM (Gradient Boosting Decision Tree).
* **Dữ liệu:** Credit Card Fraud Detection (284,807 giao dịch) từ Kaggle.
* **Cấu hình máy chủ:** Chạy trên CPU Instance để tối ưu chi phí và đảm bảo tính khả thi của bài Lab.

## 4. Kết quả thực nghiệm (Benchmark Results)

Dưới đây là các chỉ số thu được sau khi chạy huấn luyện mô hình trên máy chủ Cloud:

| Metric | Giá trị |
| :--- | :--- |
| **Load Data Time** | 2.28 s |
| **Training Time** | 2.55 s |
| **AUC-ROC** | **0.8808** |
| **Accuracy** | **0.9992** |
| **F1-Score** | 0.7783 |
| **Precision** | 0.7524 |
| **Recall** | 0.8061 |
| **Inference Latency (1 row)** | 0.00078 s |

### Chi tiết tệp `benchmark_result.json`:
```json
{
    "Load Data Time (s)": 2.28,
    "Training Time (s)": 2.55,
    "Best Iteration": 1,
    "AUC-ROC": 0.8808,
    "Accuracy": 0.9992,
    "F1-Score": 0.7783,
    "Precision": 0.7524,
    "Recall": 0.8061,
    "Inference 1 row (s)": 0.0007848739624023438
}