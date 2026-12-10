# Kênh Báo Cáo Plugin: update (server1_7943d656)

- **Mã kênh (Unit ID)**: `update`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Thư mục hệ thống Bukkit, Paper, Purpur (không phải plugin gameplay)
- **Trạng thái**: Không phải plugin - Chỉ là thư mục hệ thống (plugin_dir_only), không có JAR và không có dữ liệu cấu hình riêng

## 1. Vai Trò & Tóm Tắt
Thư mục plugins/update trên server1_7943d656 không phải là một plugin độc lập mà là thư mục tạm chờ cập nhật plugin mặc định của lõi Bukkit/Paper/Purpur được khai báo tại settings.update-folder trong bukkit.yml.

## 2. Dùng Cho Việc Gì Trong Gameplay
Không có chức năng gameplay trong server Tu Tiên hay MMORPG. Không có vật phẩm, rương, tỷ lệ, menu, lệnh, thế giới, quái hay shop nào thuộc về update. Đây chỉ là thư mục cơ chế nạp bản cập nhật plugin của lõi Purpur/Paper/Bukkit.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- Trong bukkit.yml của server1_7943d656, mục settings.update-folder được cấu hình là update. Đây là thư mục tạm mặc định của Bukkit, Paper và Purpur để đặt các file JAR plugin chờ cập nhật khi khởi động lại server.
- Trong snapshot_index.json, mục update chỉ xuất hiện trong danh sách plugin_dirs_all (plugin_dir_only), không có file JAR tương ứng trong plugin_jars_all.
- Dữ liệu trích xuất thực tế cho thấy dir_report: null, sample_files rỗng, special_summary rỗng, config_excerpts rỗng. Thư mục /root/omnisamp/is7mc_audit/snapshots/server1_7943d656/plugins/update cũng không tồn tại trên ổ đĩa của snapshot (có thể đã rỗng hoặc không được tải về khi đồng bộ snapshot).

## 4. Lệnh & Quyền Chính
- Không có lệnh hay quyền hạn nào vì update không phải plugin JAR (jar_name: null, jar_descriptor: null).

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm, rương, tỷ lệ, menu, thế giới, quái hay shop nào trong dữ liệu cấu hình của update.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Không có tích hợp trực tiếp với plugin gameplay nào dưới dạng API hay hook. Tuy nhiên, cơ chế update-folder trong bukkit.yml tác động đến toàn bộ các plugin JAR nằm trong thư mục plugins nếu quản trị viên chép file JAR mới vào plugins/update trước khi restart server.
- Trong danh sách plugin_dirs_all của server1_7943d656 còn có thư mục Updater nằm riêng biệt, không phải thư mục update này.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Xác nhận không có mã nguồn hay file JAR: trường jar_name và jar_descriptor đều là null, vì vậy không cần migrate, rebrand hay viết lại plugin này cho hệ thống OmniSMP.
- Rủi ro vận hành chung của cơ chế bukkit.yml update-folder: nếu quản trị viên bỏ nhầm file JAR lỗi, sai phiên bản hoặc trùng tên vào plugins/update trên server live, Purpur sẽ tự động ghi đè file JAR cũ trong plugins khi server khởi động lại.
- Cần kiểm tra trực tiếp trên server gốc nếu muốn biết thư mục plugins/update có đang chứa file JAR chờ cập nhật nào bị bỏ sót hay không, vì trong snapshot cục bộ thư mục này không tồn tại và dir_report là null.
