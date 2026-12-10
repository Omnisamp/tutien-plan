# Kênh Báo Cáo Plugin: NoelFlightVfx (server2_01e721c5)

- **Mã kênh (Unit ID)**: `noelflightvfx`
- **Loại**: `jar_only` | **JAR**: `NoelFlightVfx-1.0.0.jar`
- **Nhóm chức năng**: Hiệu ứng hình ảnh và trang trí sự kiện Noel (Chưa xác minh đầy đủ do chỉ có file JAR)
- **Trạng thái**: Chỉ có file JAR trên server (jar_only), thiếu thư mục cấu hình và lỗi trích xuất descriptor JAR

## 1. Vai Trò & Tóm Tắt
NoelFlightVfx tồn tại trên server2_01e721c5 dưới dạng một file JAR đơn lẻ kích thước nhỏ (NoelFlightVfx-1.0.0.jar, 18934 bytes), không có thư mục cấu hình đi kèm và bị lỗi đọc descriptor khi chụp snapshot nên chưa xác minh được tính năng thực tế.

## 2. Dùng Cho Việc Gì Trong Gameplay
Dựa trên tên plugin NoelFlightVfx-1.0.0.jar và bối cảnh server TuTien Skyblock, có thể suy đoán plugin này được thiết kế để tạo hiệu ứng hình ảnh khi bay trong sự kiện Giáng Sinh, tuy nhiên chức năng cụ thể trong gameplay chưa thể xác nhận vì không có file cấu hình và chưa giải mã được mã nguồn hay plugin.yml bên trong file JAR. Việc không có thư mục dữ liệu riêng cho thấy nhiều khả năng đây là một plugin nhỏ tự động chạy theo logic viết cứng trong code, hoặc chưa được khởi tạo thành công trên server.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- File cài đặt thực tế là plugins/NoelFlightVfx-1.0.0.jar với dung lượng 18934 bytes (khoảng 18.5 KB).
- Không có thư mục cấu hình plugins/NoelFlightVfx trong snapshot (dir_report: null, sample_files: [], config_excerpts: {}).
- Không có tệp YAML, tin nhắn, hiệu ứng particle, menu hay thiết lập tỷ lệ nào được cấu hình bên ngoài trong dữ liệu thu thập.

## 4. Lệnh & Quyền Chính
- Không có dữ liệu lệnh nào được ghi nhận trong trích xuất thực tế (commands: {}).
- Số lượng quyền ghi nhận được là 0 (permissions_count: 0) do không đọc được file descriptor của JAR.
- Không phát hiện alias lệnh nào trỏ về NoelFlightVfx trong commands.yml của server.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Vật phẩm và rương: Không có dữ liệu vật phẩm, rương hay tỷ lệ rơi nào thuộc về NoelFlightVfx trong snapshot.
- Menu và thế giới và quái và shop: Không có dữ liệu menu, shop, quái vật hay thế giới cấu hình riêng cho NoelFlightVfx.
- Ghi chú bối cảnh server: Mục XMAS2026_HAN_TINH_NGU_KIEM (Hàn Tinh Ngự Kiếm, loại FLY_SWORD) xuất hiện trong plugins/TuTienNoel/config.yml và plugins/MMOItems/item/fly_sword.yml, nhưng không có bằng chứng liên kết trực tiếp với NoelFlightVfx-1.0.0.jar.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không tìm thấy tham chiếu nào tới noelflight, noel_flight hay flightvfx trong cấu hình các plugin khác, DeluxeMenus, Skript hoặc TuTienNoel trên server2_01e721c5.
- Thông tin depend và softdepend đều rỗng do quá trình đọc metadata từ file JAR gặp lỗi.
- Trên server có sự hiện diện của sự kiện TuTienNoel (cấu hình tại plugins/TuTienNoel/config.yml) và plugin phi kiếm TuTienPhiKiem, tuy nhiên chưa có bằng chứng kỹ thuật chứng minh NoelFlightVfx có kết nối API hay phụ thuộc vào các plugin này.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Lỗi trích xuất JAR descriptor: Quá trình kiểm tra từ xa trả về lỗi "unpack requires a buffer of 32 bytes" (lỗi này cũng xảy ra với 132 file JAR khác trong snapshot_index.json), khiến các trường descriptor_type, name, version, main, authors, depend và commands đều bị null hoặc rỗng.
- Thiếu hoàn toàn file cấu hình ngoài: Không có thư mục plugins/NoelFlightVfx và không có config_excerpts, đồng nghĩa quản trị viên không thể chỉnh sửa thông số, tắt bật hiệu ứng hay thay đổi ngôn ngữ nếu thông số bị viết cứng trong JAR.
- Rủi ro tương thích và vận hành trên Purpur 1.21.11: Chưa kiểm chứng được plugin dùng API nào, có chạy bất đồng bộ hay dùng Packet/Particle gây tốn tài nguyên khi nhiều người chơi bay cùng lúc không. Cần tải file NoelFlightVfx-1.0.0.jar trực tiếp để dịch ngược mã nguồn và kiểm tra plugin.yml hoặc paper-plugin.yml trước khi đánh giá lại hoặc thay thế.
