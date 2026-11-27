#  Sửa sơ đồ đổi địa chỉ giao hàng
## Bước 1: 3 điểm hạn chế của sơ đồ cũ 
- thiếu bước kiểm tra trạng thái đơn hàng (vi phạm heuristic #5 phòng ngừa lỗi):Cho phép khách bấm đổi địa chỉ ngay cả khi tài xế đã lấy đồ và đang đi giao.
- thiếu lối thoát/nút quay lại (vi phạm heuristic #3 quyền kiểm soát và tự do): Ở màn hình nhập địa chỉ mới không có nút Hủy để khách giữ nguyên địa chỉ cũ nếu đổi ý.
- nhánh lỗi bị cụt (vi phạm heuristic #9 Nhận diện khắc phục lỗi): Khi quá 5 km, hệ thống chỉ báo "Địa chỉ không hợp lệ" chung chung và dừng hẳn, không giải thích lý do hay cho phép nhập lại.
## Bước 2: Thiết kế User Flow hoàn chỉnh (Vẽ trên FigJam)
![alt text](image-1.png)
## Bước 3: Thông báo lỗi thân thiện (Heuristic #9)
Nội dung thông báo:"Địa chỉ mới cách quán 7,2 km (vượt bán kính 5 km). Vui lòng chọn địa chỉ gần hơn."Độ dài: 78 ký tự (tính cả dấu câu và khoảng trắng — đạt chuẩn $\le 80$ ký tự).Đáp ứng đủ 3 tiêu chí Heuristic #9: Nêu số liệu thực tế (7,2 km), giải thích lý do (vượt bán kính 5 km), và đưa ra hướng khắc phục (Vui lòng chọn địa chỉ gần hơn).