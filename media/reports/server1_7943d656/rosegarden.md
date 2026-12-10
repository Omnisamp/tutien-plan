# Kênh Báo Cáo Plugin: RoseGarden (server1_7943d656)

- **Mã kênh (Unit ID)**: `rosegarden`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư viện lõi - Hạ tầng plugin
- **Trạng thái**: Chỉ có thư mục cấu hình - không có file JAR riêng, gồm 2 file .yml với tổng dung lượng 627 bytes

## 1. Vai Trò & Tóm Tắt
RoseGarden là thư viện lõi do Rosewood Development phát triển, được đóng gói nhúng bên trong các plugin thuộc hệ sinh thái Rosewood trên server server1_7943d656 chạy Purpur 1.21.11. Thư mục plugins/RoseGarden chỉ lưu cấu hình dùng chung cho việc kiểm tra cập nhật và lệnh quản trị /rwd, không tồn tại file JAR độc lập với jar_name là null và jar_descriptor là null.

## 2. Dùng Cho Việc Gì Trong Gameplay
RoseGarden không trực tiếp tạo tính năng gameplay cho người chơi. Trong vận hành server Tu Tiên và MMORPG, thư viện này đóng vai trò hạ tầng nền cho các plugin phụ thuộc, cụ thể trên server này là PlayerPoints dùng quản lý điểm và tiền tệ. Dữ liệu cấu hình không chứa bất kỳ vật phẩm, rương, tỷ lệ, menu, thế giới, quái vật hay cửa hàng nào.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Kiểm tra cập nhật toàn cục trong plugins/RoseGarden/config.yml: tham số check-updates đặt là true, bật kiểm tra bản cập nhật cho toàn bộ plugin sử dụng thư viện RoseGarden.
- Phân phối thông báo cập nhật: theo ghi chú trong config.yml, thông báo cập nhật plugin sẽ được gửi tới người chơi có quyền rosegarden.updates.
- Cấu hình lệnh dùng chung trong plugins/RoseGarden/commands/rwd.yml: enabled là true, name là rwd, aliases là danh sách rỗng, priority là false.
- Quy tắc tải lại cấu hình lệnh: theo ghi chú trong rwd.yml, việc đổi name hoặc aliases ở đầu file yêu cầu khởi động lại server để áp dụng đầy đủ.

## 4. Lệnh & Quyền Chính
- Lệnh /rwd: khai báo tại plugins/RoseGarden/commands/rwd.yml với enabled là true, name là rwd, aliases rỗng, priority là false.
- Quyền rosegarden.updates: được ghi nhận tại plugins/RoseGarden/config.yml để nhận thông báo khi plugin dùng RoseGarden có bản cập nhật mới.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ, menu, thế giới, quái vật hay cửa hàng nào trong dữ liệu của RoseGarden. Toàn bộ thư mục chỉ có 2 file là plugins/RoseGarden/config.yml dung lượng 232 bytes và plugins/RoseGarden/commands/rwd.yml dung lượng 395 bytes.

## 6. Liên Kết Hệ Sinh Thái Plugin
- PlayerPoints tại plugins/PlayerPoints: plugin của Rosewood Development đang có mặt trên server1_7943d656 với cấu hình locale vi_VN và vault false, dùng chung cấu trúc lệnh Rosewood như trong plugins/PlayerPoints/commands/points.yml.
- Không tìm thấy cấu hình của plugin nào khác trong snapshot tham chiếu trực tiếp tới từ khóa rosegarden hoặc lệnh rwd.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Cấu hình check-updates: true sẽ gửi thông báo cập nhật cho tài khoản có quyền rosegarden.updates như OP và thực hiện kết nối kiểm tra phiên bản ra ngoài. Có thể chuyển sang false nếu muốn giảm thông báo trên server vận hành.
- Lệnh /rwd đang bật với enabled: true và priority: false. Nếu không muốn lộ thông tin thư viện lõi hoặc không sử dụng lệnh này, quản trị viên có thể cân nhắc tắt bằng cách đặt enabled: false.
- Trạng thái chỉ có thư mục cấu hình không phải lỗi thiếu file vì RoseGarden được nhúng trực tiếp vào file JAR của plugin phụ thuộc như PlayerPoints.
