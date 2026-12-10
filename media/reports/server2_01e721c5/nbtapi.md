# Kênh Báo Cáo Plugin: NBTAPI (server2_01e721c5)

- **Mã kênh (Unit ID)**: `nbtapi`
- **Loại**: `plugin_dir_only` | **JAR**: `Không có JAR (chỉ có thư mục config/module)`
- **Nhóm chức năng**: Library / Core API Dependency Plugin (NBTAPI)
- **Trạng thái**: Đã kiểm tra xong - Chỉ có cấu hình mặc định tối giản, không có nội dung gameplay riêng trong thư mục NBTAPI; cần lưu ý tính tương thích phiên bản 1.21.11 và lỗi đọc descriptor của snapshot.

## 1. Vai Trò & Tóm Tắt
Plugin thư viện hỗ trợ thao tác dữ liệu NBT (plugins/item-nbt-api-plugin-2.16.0.jar) với 1 file cấu hình mặc định plugins/NBTAPI/config.yml (77 bytes) trên server Purpur 1.21.11. Không trực tiếp tạo nội dung gameplay như vật phẩm, rương, menu hay shop.

## 2. Dùng Cho Việc Gì Trong Gameplay
NBTAPI không phải plugin tạo tính năng gameplay trực tiếp cho người chơi mà là plugin thư viện nền (API) giúp các plugin khác đọc, ghi và chỉnh sửa dữ liệu NBT / CustomData trên vật phẩm, thực thể (entity) và block entity. Trong hệ sinh thái TuTien Skyblock (SuperiorSkyblock2 + TuTien + Turtle + Rozen), thư viện dạng này đóng vai trò hạ tầng để các plugin tạo trang bị, pháp bảo, đan dược, vật phẩm sự kiện hoặc GUI lưu trữ trạng thái và thuộc tính ẩn trên vật phẩm.

## 3. Tính Năng & Cấu Hình Thực Tế Đang Chạy
- bStats.enabled: true - Bật gửi dữ liệu thống kê ẩn danh về bStats.
- updateCheck.enabled: true - Bật kiểm tra phiên bản mới khi khởi động server.
- silentquickstart: false - Giữ log khởi động bình thường của NBTAPI trên console, không ẩn thông báo khởi động nhanh.
- Tổng số file cấu hình: 1 file duy nhất (plugins/NBTAPI/config.yml, kích thước 77 bytes). Không có thư mục con hay file dữ liệu bổ sung nào khác.

## 4. Lệnh & Quyền Chính
- Trong dữ liệu plugins/NBTAPI/config.yml không khai báo lệnh hay quyền (permission) nào.
- Do jar_descriptor trong snapshot_index.json bị lỗi giải nén header (unpack requires a buffer of 32 bytes) và không có file .jar cục bộ trong snapshot, không trích xuất được bảng commands/permissions từ plugin.yml của item-nbt-api-plugin-2.16.0.jar.

## 5. Chi Tiết Vật Phẩm / Rương / Menu / Dữ Liệu Cấu Hình
- Không có vật phẩm (items), rương quà (crates), tỷ lệ rơi (drop rates), menu, lệnh, thế giới (worlds), quái (mobs) hay cửa hàng (shop) nào được cấu hình trong plugins/NBTAPI/config.yml.

## 6. Liên Kết Hệ Sinh Thái Plugin
- Ghi nhận file JAR plugins/item-nbt-api-plugin-2.16.0.jar (268285 bytes) tồn tại trong snapshot_index.json của server2_01e721c5, cung cấp API đọc/ghi NBT và dữ liệu vật phẩm cho các plugin khác trên Purpur 1.21.11.
- Trong cùng thư mục plugins/ của server có nhiều plugin thường sử dụng hoặc thao tác dữ liệu NBT/vật phẩm tùy chỉnh như MMOItems, MMOItemsExpansion, ItemEdit, ItemStacker, ExcellentCrates, CrateReloaded, DeluxeMenus, SuperiorSkyblock2 và các hệ thống TuTien* / Turtle* / Rozen*.
- Lưu ý kiểm chứng: toàn bộ 132 jar_descriptors trong snapshot_index.json đều gặp lỗi 'unpack requires a buffer of 32 bytes' nên không đọc được danh sách depend/softdepend từ plugin.yml của từng JAR; không tìm thấy chuỗi 'nbtapi' trong các file config đã tải về của server.

## 7. Đánh Giá Kỹ Thuật, Rủi Ro & Tồn Đọng
- Sai lệch phân loại giữa dữ liệu trích xuất và snapshot_index.json: dữ liệu tóm tắt báo 'kind: plugin_dir_only' và 'jar_name: null' do quá trình đọc header của 132 JAR trong snapshot_index.json đều gặp lỗi 'unpack requires a buffer of 32 bytes', nhưng thực tế vẫn có plugins/item-nbt-api-plugin-2.16.0.jar (268285 bytes) trên server.
- Rủi ro tương thích phiên bản Minecraft 1.21.11 (Purpur 1.21.11-170-4ca6916): NBTAPI phụ thuộc chặt vào mapping nội bộ (NMS/DataComponents) theo từng phiên bản MC. Cần kiểm tra log khởi động thực tế để chắc chắn item-nbt-api-plugin-2.16.0.jar hỗ trợ đầy đủ 1.21.11 và không phát sinh cảnh báo mapping hoặc lỗi khi plugin TuTien/Turtle/Rozen gọi API.
- Cấu hình updateCheck.enabled: true và bStats.enabled: true tạo kết nối mạng ra ngoài lúc khởi động và vận hành; nếu server hạn chế mạng hoặc muốn giảm nhiễu console, nên cân nhắc tắt updateCheck hoặc bật silentquickstart: true.
- Mức độ bảo mật cấu hình: plugins/NBTAPI/config.yml không chứa mật khẩu, token bí mật, dữ liệu người chơi hay cấu hình cơ sở dữ liệu.
