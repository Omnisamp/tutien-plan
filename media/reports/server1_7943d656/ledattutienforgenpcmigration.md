# Kênh Báo Cáo Plugin: LeDatTuTienForgeNpcMigration (server1_7943d656)

- **Mã kênh (Unit ID)**: `ledattutienforgenpcmigration`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Công cụ di chuyển dữ liệu nội bộ - Tàn dư thư mục plugin đã gỡ bỏ
- **Trạng thái**: Thư mục dữ liệu cũ còn sót lại - Không hoạt động do thiếu file JAR

## 1. Vai Trò & Tóm Tắt
LeDatTuTienForgeNpcMigration trên server1_7943d656 chỉ là một thư mục dữ liệu còn sót lại ở trạng thái plugin_dir_only, không có file JAR cài đặt và không chứa bất kỳ file cấu hình văn bản nào. Trong thư mục chỉ ghi nhận đúng 1 mục mang tên backup với kích thước 1 byte và đã bị bỏ qua trong quá trình trích xuất snapshot.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có tính năng gameplay trực tiếp đang vận hành cho người chơi. Theo tên gọi LeDatTuTienForgeNpcMigration và dữ liệu thực tế không còn file JAR, đây nhiều khả năng là thư mục còn sót lại của một plugin hoặc công cụ chuyển đổi dữ liệu NPC hệ thống Luyện Khí đã được sử dụng trước đó và đã gỡ bỏ khỏi server. Do không có file JAR và không có file cấu hình nào, không thể xác nhận tính năng thực thi cụ thể ngoài dấu vết mục backup 1 byte.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Không có file cấu hình văn bản nào được tải về trong snapshot, total_files_seen là 1, downloaded_count là 0, sample_files và config_excerpts đều rỗng.
- Mục duy nhất được ghi nhận trên server gốc là plugins/LeDatTuTienForgeNpcMigration/backup với dung lượng 1 byte, không có phần mở rộng file, bị bỏ qua khi thu thập dưới nhóm non_text_(none).
- Thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/LeDatTuTienForgeNpcMigration không tồn tại trên ổ đĩa snapshot do không có file nào được tải xuống.

## 4. Lệnh & Quyền Chính
- Không có dữ liệu lệnh hoặc quyền hạn: thư mục chỉ ở trạng thái plugin_dir_only, jar_name là null và jar_descriptor là null nên không trích xuất được plugin.yml hay paper-plugin.yml.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có dữ liệu vật phẩm, rương, tỷ lệ, menu, lệnh, thế giới, quái vật hay shop nào trong thư mục này do special_summary và config_excerpts đều rỗng.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không ghi nhận cấu hình kết nối trực tiếp vì không có dữ liệu file cấu hình hoặc mã mô tả JAR.
- Trong cùng snapshot server1_7943d656 có sự hiện diện của các thư mục plugin liên quan đến hệ thống rèn và NPC gồm TuTienForge, LeDatTheForge và FancyNpcs. Kiểm tra tìm kiếm trên snapshot không thấy chuỗi tham chiếu nào tới LeDatTuTienForgeNpcMigration.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Plugin không thể nạp hoặc chạy trên Purpur 1.21.11 vì không có file JAR trong thư mục plugins.
- Mục plugins/LeDatTuTienForgeNpcMigration/backup có dung lượng chỉ 1 byte và không có đuôi file, không đủ thông tin để phục hồi dữ liệu sao lưu nếu có sự cố.
- Thư mục tồn đọng thương hiệu nội bộ cũ LeDat và nhiều khả năng là rác sau quá trình migration. Cần kiểm tra trực tiếp trên server gốc xem mục backup này là file trống hay thư mục rỗng, sau đó xóa bỏ thư mục LeDatTuTienForgeNpcMigration để làm sạch môi trường vận hành trước khi đóng gói bản chính thức.
