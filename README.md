# Nghiên Cứu và Xây Dựng Mô Hình Học Sâu Hỗ Trợ Phân Loại Bệnh Trên Lá Cà Chua

## Giới thiệu
Đây là kho lưu trữ **báo cáo hoàn chỉnh** của đồ án **Nghiên cứu và xây dựng mô hình học sâu hỗ trợ phân loại bệnh trên lá cà chua**. Đề tài ứng dụng các kiến trúc mạng nơ-ron tích chập (CNN) để tự động nhận diện, phân loại 10 trạng thái lá cà chua (bao gồm lá khỏe mạnh và 9 loại bệnh phổ biến), kết hợp trực quan hóa vùng bệnh bằng **Grad-CAM** trên ứng dụng web.

## Mã nguồn (Source Code) & Dữ liệu
> **Lưu ý:** Toàn bộ mã nguồn huấn luyện mô hình, xử lý dữ liệu và ứng dụng web demo **được lưu trữ trên Google Drive**.
> 
> Bạn đọc vui lòng mở file báo cáo có trong repository này và truy cập **đường link Google Drive được đặt ở cuối mục 3.1.2 (Chương 3)** để tải về toàn bộ code.

## Nội dung chính của đồ án
* **Bài toán:** Phân loại 10 lớp bệnh và lá khỏe mạnh trên lá cà chua (kích thước ảnh đầu vào `224x224`).
* **Mô hình so sánh & triển khai:**
  * **MobileNetV3-Small** (1.53M tham số) – tối ưu cho thiết bị cấu hình nhẹ.
  * **ResNet-50** (23.53M tham số) – kiến trúc mạng sâu cho độ chính xác cao.
* **Giải thích mô hình (XAI):** Tích hợp **Grad-CAM** giúp khoanh vùng trực quan khu vực lá bị bệnh mà mô hình tập trung khi đưa ra dự đoán.
* **Ứng dụng Web Demo:** Xây dựng backend bằng **FastAPI** kết nối giao diện web, cho phép tải ảnh lá cà chua, chuyển đổi linh hoạt giữa hai mô hình, tùy chỉnh độ mờ lớp phủ Grad-CAM và xem bảng xác suất Softmax.

## Cấu trúc Repository
```text
.
├── 1_2_LeThiTinh_DuongNhuQuynh_PhanLoaiBenhLaCaChua.pdf    # File báo cáo hoàn chỉnh (chứa link Drive mã nguồn ở cuối mục 3.1.2 Chương 3)
└── README.md            # File giới thiệu thông tin đồ án
